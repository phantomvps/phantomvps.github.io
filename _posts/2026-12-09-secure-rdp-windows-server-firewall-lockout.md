---
layout: post
title: "Securing RDP on Windows Server: firewall scope, lockout policy, NLA and event logs"
description: "Lock down Remote Desktop on a Windows Server VPS with PowerShell: scope the firewall, set lockout, enforce NLA, read 4625 events, tunnel RDP."
date: 2026-12-09 00:45:06 +0000
tags: ["windows", "security", "sysadmin", "powershell"]
canonical_url: "https://dev.to/phantomvps/securing-rdp-on-windows-server-firewall-scope-lockout-policy-nla-and-event-logs-5aaa"
---
A Windows server with port 3389 open to the whole internet starts collecting password guesses within minutes. Changing the Administrator password and running Windows Update are the obvious first steps. This guide covers the next layer, the one that actually stops the guessing: who may reach RDP at all, what happens after failed attempts, and how to see what is going on.

Everything below runs in an elevated PowerShell session on Windows Server 2016, 2019, 2022 or 2025.

## 1. Before you touch anything: have a way back in

Every change in this guide can lock you out if you get it wrong. Before you start:

- Make sure you know how to reach the server **without** RDP. Most VPS plans have a web-based VNC console; dedicated servers usually have IPMI/KVM.
- Keep your current RDP session open while you test changes from a **second** connection.
- Note your own public IP address (search "what is my IP" from your workstation, or run `curl ifconfig.co` there).

## 2. Scope the firewall rule to your own addresses

This is the single most effective control. If only your IP can reach port 3389, brute force from the rest of the internet stops at the firewall.

Look at the built-in Remote Desktop rules first:

```powershell
Get-NetFirewallRule -DisplayGroup "Remote Desktop" |
  Select-Object Name, DisplayName, Enabled, Profile, Direction
Get-NetFirewallRule -DisplayGroup "Remote Desktop" | Get-NetFirewallAddressFilter
```

On a default install you will see TCP and UDP rules (`RemoteDesktop-UserMode-In-TCP` and `-UDP`) with `RemoteAddress : Any`.

Restrict them to your addresses. You can list single IPs, CIDR ranges, or both:

```powershell
Set-NetFirewallRule -DisplayGroup "Remote Desktop" `
  -RemoteAddress 203.0.113.10, 198.51.100.0/24
```

The display group name is translated on non-English Windows. The language-neutral way to address the same group is its resource string:

```powershell
Set-NetFirewallRule -Group "@FirewallAPI.dll,-28752" -RemoteAddress 203.0.113.10
```

Then confirm from the second connection that you can still log in, and from somewhere else (a phone hotspot works) that you cannot.

Two details that catch people:

- **Duplicate rules.** Some images ship an extra custom "allow 3389" rule. `Get-NetFirewallPortFilter | Where-Object LocalPort -eq 3389 | Get-NetFirewallRule` lists every rule that touches the port. Any rule with `RemoteAddress Any` still opens the door.
- **Dynamic home IPs.** If your address changes often, scoping to a single IP becomes painful. That is the case for the tunnel approach in section 6.

## 3. Account lockout policy

Lockout turns an unlimited guessing game into a few attempts per window. Check the current values:

```powershell
net accounts
```

Set threshold, duration and observation window (minutes):

```powershell
net accounts /lockoutthreshold:5 /lockoutduration:30 /lockoutwindow:30
```

The same settings live in `secpol.msc` under **Account Policies -> Account Lockout Policy**. On a domain controller they come from Group Policy instead and `net accounts` changes are overwritten.

Things to know about the built-in Administrator:

- Historically the built-in Administrator account (the one with RID 500) was exempt from lockout. Recent Windows builds add a policy **"Allow Administrator account lockout"** in the same secpol section. Check that it is enabled on your build; if it is missing, the Administrator account is not protected by your threshold.
- Lockout also means an attacker can lock *you* out by guessing. That is the reason firewall scoping (section 2) comes first: with a scoped rule, nobody else gets close enough to trigger it.

## 4. Use a named admin account, then rename or disable Administrator

Bots try `Administrator`, `admin` and a short list of common names. Create your own admin account and use it for RDP:

```powershell
$pw = Read-Host -AsSecureString "Password"
New-LocalUser -Name "opsadmin" -Password $pw -PasswordNeverExpires
Add-LocalGroupMember -Group "Administrators" -Member "opsadmin"
```

Log in as the new account in a **new** RDP session and confirm it has admin rights. Only then:

```powershell
Rename-LocalUser -Name "Administrator" -NewName "lx-7f3k"   # or:
Disable-LocalUser -Name "Administrator"
```

Caveats:

- Renaming removes noise, not risk. The account keeps its SID, and a weak password is still weak.
- Do not disable Administrator until the second admin account has worked across a full logoff and logon.
- Some hosting control panels reset the password of the account named `Administrator`. If you rename or disable it, a panel-driven password reset may no longer give you a working login. Keep the console route from section 1 in mind.

## 5. Network Level Authentication (NLA)

With NLA the client must authenticate before a full desktop session is created. That reduces resource use per attempt and blocks a class of pre-authentication bugs. Check it:

```powershell
(Get-CimInstance -Namespace root\cimv2\TerminalServices `
  -ClassName Win32_TSGeneralSetting -Filter "TerminalName='RDP-tcp'").UserAuthenticationRequired
```

`1` means NLA is required. To enforce it:

```powershell
Set-ItemProperty -Path 'HKLM:\SYSTEM\CurrentControlSet\Control\Terminal Server\WinStations\RDP-Tcp' `
  -Name UserAuthentication -Value 1
```

Every current RDP client (mstsc, the Windows App on macOS, FreeRDP, Remmina) supports NLA.

## 6. Read the Security log: who is knocking?

Three event IDs tell most of the story:

| Event ID | Meaning |
|---|---|
| 4625 | Failed logon |
| 4624 | Successful logon (Logon Type 10 = RemoteInteractive; with NLA you also see Type 3) |
| 4740 | An account was locked out |

Top source IPs of failed logons in the last 24 hours:

```powershell
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4625; StartTime=(Get-Date).AddHours(-24)} |
  ForEach-Object {
    $d = ([xml]$_.ToXml()).Event.EventData.Data
    [pscustomobject]@{
      User = ($d | Where-Object Name -eq 'TargetUserName').'#text'
      IP   = ($d | Where-Object Name -eq 'IpAddress').'#text'
    }
  } | Group-Object IP | Sort-Object Count -Descending | Select-Object -First 10 Count, Name
```

Successful remote logons, so you can spot one that was not you:

```powershell
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4624; StartTime=(Get-Date).AddDays(-7)} |
  Where-Object { $_.Properties[8].Value -in 3,10 } |
  Select-Object TimeCreated, @{n='User';e={$_.Properties[5].Value}}, @{n='IP';e={$_.Properties[18].Value}}
```

Lockouts:

```powershell
Get-WinEvent -FilterHashtable @{LogName='Security'; Id=4740} -MaxEvents 20 |
  Select-Object TimeCreated, Message
```

If the 4625 count drops to near zero after section 2, the firewall scope is doing its job.

## 7. Better than an open port: tunnel RDP

The strongest setup does not expose 3389 at all.

**Over SSH.** Windows Server 2019 and later include OpenSSH Server as an optional feature:

```powershell
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
Set-Service -Name sshd -StartupType Automatic
Get-NetFirewallRule -Name *OpenSSH* | Select-Object Name, Enabled
```

Put your public key in `C:\ProgramData\ssh\administrators_authorized_keys` for admin accounts, then disable password authentication in `C:\ProgramData\ssh\sshd_config`. From your workstation:

```bash
ssh -N -L 13389:127.0.0.1:3389 opsadmin@SERVER_IP
```

Point your RDP client at `localhost:13389`. Once that works, disable the public RDP rules; the tunnel arrives on loopback and keeps working:

```powershell
Disable-NetFirewallRule -DisplayGroup "Remote Desktop"
```

**Over WireGuard.** Install the WireGuard client on the server, connect your devices to it, and scope the RDP rule to the tunnel subnet only (for example `-RemoteAddress 10.8.0.0/24`). This suits teams and dynamic IPs well.

## 8. What changing the port does (and does not) do

Moving RDP to port 33890 cuts log noise from the laziest scanners. It is not access control: internet-wide scanners sweep all 65535 ports, and RDP identifies itself on any port. Treat a custom port as cosmetic and rely on sections 2 to 7.

## Quick checklist

- Firewall rule scoped to your IPs, or RDP disabled in favour of a tunnel
- Lockout threshold set, and "Allow Administrator account lockout" checked
- A named admin account; Administrator renamed or disabled after testing
- NLA required
- A look at 4625/4624/4740 now and then

I work with [PhantomVPS](https://phantomvps.com/windows-vps?ref=github-pages), which offers Windows VPS and servers paid with crypto, with a browser console on Instant VPS plans for exactly the moment a firewall change goes wrong. The steps above apply to any Windows Server, wherever it runs.
