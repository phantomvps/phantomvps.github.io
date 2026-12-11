---
layout: post
title: "Run Freqtrade on a VPS with Docker: dry run, backtesting, FreqUI over SSH and safe API keys"
description: "Freqtrade on Ubuntu 24.04 / Debian 12 with Docker Compose: dry run first, backtests, private FreqUI, Telegram alerts and locked-down API keys."
date: 2026-12-11 16:45:03 +0000
tags: ["python", "docker", "crypto", "tutorial"]
canonical_url: "https://dev.to/phantomvps/run-freqtrade-on-a-vps-with-docker-dry-run-backtesting-frequi-over-ssh-and-safe-api-keys-3ln5"
---
Freqtrade is an open-source crypto trading bot written in Python. It backtests strategies against historical data, runs them in a simulated "dry run" mode, and trades live through exchange APIs. Running it on a VPS instead of a laptop means it keeps working when your laptop sleeps.

This guide follows the official Docker setup and adds the parts that matter on a server: keeping the web UI off the public internet, restricting exchange keys, and making sure the clock is right.

**Not financial advice.** Automated trading can lose money quickly, including through bugs, exchange outages or a strategy that simply doesn't work. The sample strategy is a demo. Use dry run for a long time before risking anything.

## 1. The server

Freqtrade itself is light. A VPS with 2 vCPU and 2 to 4 GB RAM runs a bot comfortably; backtesting and hyperparameter optimisation (hyperopt) are CPU-hungry, so give it more cores if you plan to optimise on the server. Pick a location with low latency to your exchange's API, and measure it:

```bash
curl -o /dev/null -s -w 'connect %{time_connect}s  tls %{time_appconnect}s  total %{time_total}s\n' \
  https://api.your-exchange.example/
```

Harden SSH and enable a firewall first. The open-source [vps-first-steps](https://github.com/phantomvps/vps-first-steps) script covers updates, ufw, fail2ban and key-only SSH:

```bash
curl -fsSLO https://raw.githubusercontent.com/phantomvps/vps-first-steps/main/vps-first-steps.sh
less vps-first-steps.sh
sudo bash vps-first-steps.sh --user trader
```

No extra ports need to be opened for Freqtrade.

## 2. Correct time

Exchanges reject signed API requests whose timestamp is off by more than a small window. Check synchronisation:

```bash
timedatectl
```

`System clock synchronized: yes` is what you want. If it says `no`, install a client: `sudo apt install -y systemd-timesyncd` (or `chrony`) and check again.

## 3. Install Docker

From Docker's repository (works on Ubuntu and Debian):

```bash
sudo apt update && sudo apt install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
. /etc/os-release
sudo curl -fsSL "https://download.docker.com/linux/$ID/gpg" -o /etc/apt/keyrings/docker.asc
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/$ID $VERSION_CODENAME stable" \
  | sudo tee /etc/apt/sources.list.d/docker.list
sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo usermod -aG docker trader     # log out and back in afterwards
```

Membership in the `docker` group is effectively root on that machine, so only add your own admin user.

## 4. Freqtrade with Docker Compose

These steps come from the official Freqtrade Docker quickstart:

```bash
mkdir ~/ft_userdata && cd ~/ft_userdata
curl https://raw.githubusercontent.com/freqtrade/freqtrade/stable/docker-compose.yml -o docker-compose.yml
docker compose pull
docker compose run --rm freqtrade create-userdir --userdir user_data
docker compose run --rm freqtrade new-config --config user_data/config.json
```

`new-config` asks a series of questions. Answer:

- **Dry run: yes.** It simulates trades with a virtual wallet.
- **Exchange:** yours. You can leave the API key empty for dry run.
- **Telegram:** yes if you want notifications (see section 7).
- **FreqUI / API server:** yes. When asked for the listen address, keep `0.0.0.0`. That is *inside* the container; the compose file decides what the host exposes.

Open `docker-compose.yml` and check the ports line:

```yaml
    ports:
      - "127.0.0.1:8080:8080"
```

The official file binds the API to localhost only. Keep it that way. Docker-published ports bypass ufw, so `"8080:8080"` would expose the bot's control interface to the internet even with a firewall enabled.

## 5. Backtest before anything else

Download historical candles and run the sample strategy against them:

```bash
docker compose run --rm freqtrade download-data \
  --config user_data/config.json --timeframes 5m --days 90

docker compose run --rm freqtrade backtesting \
  --config user_data/config.json --strategy SampleStrategy --timeframe 5m
```

`download-data` uses the exchange and pair list from your config. The backtest prints a table with trades, profit, drawdown and win rate per pair. Read the drawdown column as carefully as the profit column, and remember a backtest only shows how rules would have behaved on past data.

Your own strategies go in `user_data/strategies/`. Change the `--strategy` name in the `command:` section of `docker-compose.yml` to run one.

## 6. Start the dry run

```bash
docker compose up -d
docker compose ps
docker compose logs -f
```

Trading mode must run with `up -d`, not `run`: the official docs point out that `up` sets up port forwarding and restarts the container after a reboot (`restart: unless-stopped` is in the compose file). Logs also go to `user_data/logs/freqtrade.log`, and trades to `user_data/tradesv3.sqlite`.

## 7. FreqUI through an SSH tunnel

FreqUI does not do HTTPS by itself, and the Freqtrade docs advise against exposing it directly. From your own computer:

```bash
ssh -N -L 8080:127.0.0.1:8080 trader@YOUR_SERVER_IP
```

Then open `http://localhost:8080` in your browser and log in with the API username and password from `config.json`. The traffic travels inside SSH. For permanent access from several devices, a WireGuard tunnel to the VPS does the same job.

Check that the `api_server` section in `config.json` has a strong `password` and long random `jwt_secret_key` and `ws_token` values. Generate them with:

```bash
openssl rand -hex 32
```

### Telegram notifications

In `config.json`:

```json
"telegram": {
    "enabled": true,
    "token": "123456:ABC-your-bot-token",
    "chat_id": "your-numeric-chat-id"
}
```

Create the bot with @BotFather and get your chat ID from a message to the bot. Freqtrade answers commands such as `/status`, `/profit` and `/stopentry` only from that chat ID. Restart with `docker compose up -d` after editing.

## 8. Going live: lock down the API key

When (and if) you switch `dry_run` to `false`, the exchange key is the most valuable thing on the server. On the exchange:

1. Create a **new key just for this bot**.
2. Enable **trading only**. Never enable withdrawals.
3. Restrict the key to your **VPS IP address** (most exchanges call this an IP allowlist or whitelist). A stolen key then doesn't work from anywhere else.

On the server:

```bash
chmod 600 ~/ft_userdata/user_data/config.json
```

Keep backups of `config.json` and your strategies off the server, encrypted. Don't commit the config to a public Git repository; secrets in public repos are scraped within minutes.

## 9. Updates

```bash
cd ~/ft_userdata
docker compose pull
docker compose up -d
```

Read the Freqtrade changelog before updating a live bot, since some releases change config options or strategy interfaces. Then watch the logs for a few minutes.

## Operational checklist

- [ ] Clock synchronised (`timedatectl`)
- [ ] API port bound to `127.0.0.1`, FreqUI only through SSH or WireGuard
- [ ] Dry run for weeks before live
- [ ] Exchange key: trade-only, no withdrawals, IP-restricted
- [ ] Telegram alerts on, so you hear about errors
- [ ] Config and strategies backed up off the server

I work with [PhantomVPS](https://phantomvps.com/trading-bot-vps?ref=github-pages), which offers VPS and dedicated servers with root access, paid with Monero, Bitcoin, Litecoin, USDT, USDC, SOL or TRX; trading bots are one of the uses listed there. The setup above works on any Linux VPS.
