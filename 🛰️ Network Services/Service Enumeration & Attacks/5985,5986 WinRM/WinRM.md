# WinRM — 5985, 5986

## Goal

A shell with valid credentials or a hash. On the AD set this is often the shell.

## Enumeration

### Footprinting

```shell
nmap <ip> -p 5985,5986 -sV -sC --disable-arp-ping -n
# 5985 (HTTP), 5986 (HTTPS)
nmap <ip> -p 5985,5986 --script http-*    # banner, auth methods
```

### Interact

```shell
evil-winrm -i <ip> -u <user> -p <pass>
evil-winrm -i <ip> -u <user> -H <nthash>
evil-winrm -i <ip> -u <user> -p <pass> -S   # HTTPS (5986)
```

```powershell
Enter-PSSession -ComputerName <ip> -Credential <cred>
Invoke-Command -ComputerName <ip> -ScriptBlock { whoami } -Credential <cred>
```

## Attacks

Full list with commands: [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/5985,5986 WinRM/WinRM Attacks|WinRM Attacks]].

| # | Attack | Dedicated note |
|---|--------|----------------|
| 1 | Password spraying | [[OSCP/TTP/🧩 Pre-exploitation/Password Attacks/Index\|Password Attacks]] |
| 2 | Pass the Hash | [[OSCP/TTP/🗄️ Active Directory/Lateral Movement/Pass the Hash\|Pass the Hash]] |
| 3 | Lateral movement | — |

## Dangerous Settings

```shell
# WinRM enabled for non-admin users
# HTTP (5985) exposed without TLS
# Unconstrained delegation on the host
```

## Next

| Finding | Go to |
| --- | --- |
| Valid creds | `evil-winrm`, then local enumeration |
| Admin creds | SAM dump, then Pass the Hash |
| Domain admin | [[DCSync\|DCSync]] |

## Seen in

- **MAIL** (Challenge Lab 2 - Relia) — 5985/5986 open. [[OSCP/Challange Labs/Challange 2 - Relia/Penetration Test/External/192.168.X.189 MAIL/Recon/Port Scan|Port Scan]]

  ```shell
  nmap <ip> -p 5985,5986 -sV -sC
  ```

- **MAILSRV1** (Assembling the Pieces) — 5985 open. [[OSCP/Assembling the Pieces/Beyond/MAILSRV1/Port Scan|Port Scan]]

  ```shell
  nmap <ip> -p 5985 -sV -sC
  ```
