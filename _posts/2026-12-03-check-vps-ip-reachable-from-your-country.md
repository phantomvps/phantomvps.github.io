---
layout: post
title: "How to check if a VPS IP is reachable (or blocked) from your country before you buy"
description: "Ping, mtr, TCP and UDP tests, SNI vs IP blocking, and multi-country checks to know if a server IP works from your network before paying."
date: 2026-12-03 00:45:04 +0000
tags: ["networking", "linux", "vps", "tutorial"]
canonical_url: "https://dev.to/phantomvps/how-to-check-if-a-vps-ip-is-reachable-or-blocked-from-your-country-before-you-buy-3oba"
---
Some networks block single IP addresses or whole ranges. Others leave the address alone and filter by protocol, by
domain name in the TLS handshake, or by DNS. If you rent a server and only then discover that it cannot be reached
from where you or your users are, you have lost a month's fee and an afternoon of setup.

This guide is a repeatable test plan you can run in ten minutes from your own connection, before you pay. It works
from Linux and macOS; Windows equivalents are noted.

## What you need

- A few **test IPs** from the provider, in the same location and ideally the same network block as the VPS you would
  get. A test IP in another city or another range proves little about yours.
- The tools below. On Ubuntu 24.04 / Debian 12:

```bash
sudo apt update
sudo apt install -y mtr-tiny netcat-openbsd curl dnsutils traceroute
```

On macOS, `ping`, `nc`, `curl` and `traceroute` are built in; `mtr` is available through Homebrew.

## Step 1: Ping (does a route exist at all?)

```bash
ping -c 20 TEST_IP
```

Look at two numbers: packet loss and the average round-trip time. Replies prove a route exists and give you a latency
baseline. **No replies does not prove a block**: many hosts and networks filter ICMP. Keep going.

## Step 2: mtr (where does it break?)

`mtr` combines ping and traceroute and shows loss per hop:

```bash
mtr -rwc 50 TEST_IP              # ICMP, 50 cycles, wide report
sudo mtr -rwc 50 -T -P 443 TEST_IP   # TCP SYN to port 443 instead of ICMP
```

How to read it:

- Loss on a **middle hop** that does not continue to the following hops is normal: routers often rate-limit replies
  to probes aimed at themselves.
- Loss that **starts at a hop and continues to the last line** is real loss on the path.
- If ICMP dies but the TCP mode (`-T -P 443`) reaches the destination, ICMP is filtered and TCP works. That is the
  result that matters for most services.

On Windows, use `tracert TEST_IP` and `pathping TEST_IP`.

## Step 3: TCP (what your service actually uses)

```bash
nc -vz -w 5 TEST_IP 443
nc -vz -w 5 TEST_IP 22
curl -v --connect-timeout 5 https://TEST_IP/ -k -o /dev/null
```

The three possible answers mean very different things:

| Result | Meaning |
|---|---|
| `succeeded` / `Connected` | Path open, something listens on the port. |
| `Connection refused` | **Good news.** Your packet reached the machine and it answered with a reset: nothing listens on that port, but nothing in between blocks it. |
| Timeout | Packets are dropped somewhere: a firewall on the target, or filtering on the path. Compare with another port and another test IP before concluding. |

If port 22 and 443 time out on one test IP but connect or refuse on another IP in the same location, you are probably
looking at an address-level or range-level block.

## Step 4: Separate IP blocking from SNI and DNS blocking

Filtering does not always target the IP. Two quick checks help you tell the cases apart.

**DNS.** Compare your normal resolver with a resolver you choose:

```bash
dig +short example.com
dig +short example.com @9.9.9.9
```

Different answers, or an answer that points to a local "blocked" page, mean the block is in DNS, not on the server.

**SNI.** In a TLS connection the domain name travels in clear text in the handshake (the SNI field), and some networks
filter on it. `curl --resolve` lets you pin a name to an IP and see whether the name or the address is the problem:

```bash
# Same IP, harmless name: does the handshake complete?
curl -sv --connect-timeout 5 --resolve test.example:443:TEST_IP https://test.example/ -k -o /dev/null

# Same IP, the name you plan to use: does it now fail?
curl -sv --connect-timeout 5 --resolve yourdomain.tld:443:TEST_IP https://yourdomain.tld/ -k -o /dev/null
```

If the first handshake completes and the second resets or stalls, the filter is matching the name, not the IP.
Changing servers will not fix that; changing the name or the protocol might.

## Step 5: UDP (only testable with a listener)

WireGuard and many game servers use UDP. UDP has no handshake, so a "test" against an address that nobody listens on
tells you nothing. You can only test UDP properly once you have a server, so do it in the first hour after buying:

```bash
# On the server (allow the port in the firewall first, e.g. sudo ufw allow 51820/udp)
nc -u -l 51820

# On your computer
nc -u SERVER_IP 51820
# type a line and press Enter: it should appear on the server
```

If text arrives in one direction, UDP on that port works from your network. Stop the listener before you install the
real service on that port.

## Step 6: Test from more than one place

Your own connection is one data point. To know whether a problem is your ISP or the whole country:

- **check-host.net** runs ping, TCP and HTTP checks from many countries and shows the results side by side.
- **RIPE Atlas** has thousands of probes inside residential and mobile networks; you can run ping, traceroute and DNS
  measurements from a chosen country (it uses a credit system you earn by hosting a probe or get from other users).
- If your users are in a specific country, ask one of them to run steps 1 to 3 and send you the output.

## Step 7: Do not forget IPv6

If the server has an IPv6 address, test it separately. IPv4 and IPv6 often take different paths and are filtered
differently:

```bash
ping -6 -c 10 TEST_IPV6
nc -6 -vz -w 5 TEST_IPV6 443
```

A client that prefers IPv6 and gets silently dropped will feel "slow" for a few seconds before it falls back to IPv4,
so a broken IPv6 path is worth finding early.

## Step 8: Reduce the cost of being wrong

Even a perfect test of a test IP says nothing certain about the specific address you will receive, because filtering
of individual addresses changes over time. So:

1. Buy the **smallest plan, billed monthly**, in the location that tested best.
2. Re-run steps 1, 3 and 5 against the **real** IP within the first hours.
3. Prefer a provider that replaces an address which does not work for you.
4. Remember that the protocol matters as much as the address: many networks filter by traffic fingerprint, so pick a
   protocol designed for hostile networks if that is your situation.

## A copy-paste checklist

```bash
IP=TEST_IP
ping -c 20 "$IP"
mtr -rwc 50 "$IP"
sudo mtr -rwc 50 -T -P 443 "$IP"
for p in 22 80 443; do nc -vz -w 5 "$IP" "$p"; done
```

Save the output with the date. If something changes later, you have a baseline to compare against.

## Test IPs you can use today

I work with PhantomVPS, and our [network page](https://phantomvps.com/network?ref=github-pages) lists public test IPs that answer ping
and traceroute: Amsterdam `43.250.52.44`, Paris `82.21.201.61`, New York `103.41.177.244` and Hong Kong
`103.109.100.205`. If you need test addresses from the same network as a VPS, open a ticket or email support with the
location. And if the IP of your new server cannot be reached from where you need it, open a ticket and it will be
replaced. A shorter version of this method is on our blog:
[how to test a VPS IP from your country before you buy](https://phantomvps.com/blog/check-vps-ip-reachability?ref=github-pages).
