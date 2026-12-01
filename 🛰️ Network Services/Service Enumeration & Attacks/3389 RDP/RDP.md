# RDP — 3389

## Goal

Valid credentials, session access, NLA status. A working RDP login is a shell, not a detail.

## Enumeration

### Footprinting

```shell
nmap <ip> -p 3389 -sV -sC
nmap <ip> -p 3389 -sV -sC --script rdp*   # all rdp scripts
```

### Security check

```shell
sudo cpan
cpan > install Encoding::BER
git clone https://github.com/CiscoCXSecurity/rdp-sec-check.git && cd rdp-sec-check
./rdp-sec-check.pl <ip>
```

> Checks NLA, encryption level and supported protocols.

### Interact

```shell
xfreerdp /u:<user> /p:<pass> /v:<ip>
xfreerdp /u:<user> /p:<pass> /v:<ip> /drive:share,/tmp   # share a local folder
xfreerdp /u:<user> /p:<pass> /v:<ip> /cert:ignore
```

> Other clients: Remmina, rdesktop. See [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/3389 RDP/Tools/xfreerdp|xfreerdp]], [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/3389 RDP/Tools/Remmina|Remmina]], [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/3389 RDP/Tools/Rdesktop|Rdesktop]].

## Attacks

Full list with commands: [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/3389 RDP/RDP Attacks|RDP Attacks]].

| # | Attack | Dedicated note |
|---|--------|----------------|
| 1 | Password spraying | [[OSCP/TTP/🧩 Pre-exploitation/Password Attacks/Index\|Password Attacks]] |
| 2 | Pass the Hash (Restricted Admin) | — |
| 3 | Session hijacking | — |
| 4 | BlueKeep (CVE-2019-0708) | — |

## Dangerous Settings

```shell
# NLA disabled → password spraying is easier
# Weak encryption level
# RDP exposed to the internet
# Users with RDP rights but no MFA
```

## Next

| Finding | Go to |
| --- | --- |
| Valid creds | log in, then local enumeration |
| Admin creds | disable NLA, then Pass the Hash |
| Old Windows 7/2008 | check BlueKeep |

## Seen in

- **Relia** (Challenge Lab 2) — RDP spraying across the internal range with `nxc rdp`, NLA status per host, then `xfreerdp` through ligolo-ng. [[OSCP/Challange Labs/Challange 2 - Relia/Penetration Test/Internal/Brute Force/Michelle|Michelle]]

  ```shell
  nxc rdp intranet.txt -u '<user>' -p '<pass>'
  xfreerdp /v:<ip> /u:<user> /p:'<pass>' /d:relia.com /cert:ignore
  ```

- **WEB02** (Challenge Lab 2 - Relia) — 3389/tcp `ms-wbt-server`, `rdp-ntlm-info` exposes the hostname. [[OSCP/Challange Labs/Challange 2 - Relia/Penetration Test/External/192.168.X.247 WEB02/Recon/Port Scan|Port Scan]]

  ```shell
  nmap <ip> -p 3389 -sV -sC
  ```

- **SECURE** (Challenge Lab 0 - Secura) — RDP login with `xfreerdp3` and a shared drive. [[OSCP/Challange Labs/Challange 0 - Secura/notes|notes]]

  ```shell
  xfreerdp3 /cert:ignore /u:<user> /p:'<pass>' /v:<ip> /drive:/tmp/tmp
  ```
