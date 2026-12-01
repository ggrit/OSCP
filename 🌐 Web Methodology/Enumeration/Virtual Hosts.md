---
aliases: [VHOSTS, vhost, Virtual Host]
tags: [oscp, recon, web]
---
# Virtual Hosts

## When

HTTP is open. Do this **before** a long dir brute: a different vhost is often a different app.

## Goal

A `Host:` **header** that changes the response compared to the raw IP. A vhost is often the foothold, not a detail.

## Enumeration

### Baseline

```shell
curl -s http://<ip> | wc -c                              # size of the default page
curl -s -H "Host: doesnotexist.<domain>" http://<ip> | wc -c   # size of a miss
curl -s -I http://<ip> | grep -i location                # redirect to a hostname?
```

> If the default page and the miss have the same size, filter on that size. If the server redirects to a hostname, that hostname is a vhost.

### gobuster

```shell
gobuster vhost -u http://<domain> -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt --append-domain -t 50
gobuster vhost -u http://<ip> --domain <domain> -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt --append-domain -t 50
gobuster vhost -u http://<domain> -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt -t 50
```

### ffuf

```shell
ffuf -c -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt -u http://<domain> -H "Host: FUZZ.<domain>" -fs <size>
ffuf -w <wordlist> -u http://<domain>/ -H "Host: FUZZ.<domain>" -ac
ffuf -c -w /usr/share/seclists/Discovery/DNS/namelist.txt -u http://<ip>/ -H "Host: FUZZ" -fs <size>
```

> `-fs <size>` filters the miss size. `-ac` auto-calibrates and is easier when the size varies.

### Wordlists

```text
/usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt
/usr/share/seclists/Discovery/DNS/subdomains-top1million-110000.txt
/usr/share/seclists/Discovery/DNS/namelist.txt
/usr/share/seclists/Discovery/DNS/dns-Jhaddix.txt
```

> Start with the 5000 list, then the 110000 one only if nothing turns up. `namelist.txt` is for bare names without a domain suffix.

### Short names (no domain suffix)

```shell
ffuf -c -w /usr/share/seclists/Discovery/DNS/namelist.txt -u http://<ip>/ -H "Host: FUZZ" -fs <size>
```

> Useful when the app answers to a bare name (`intranet`, `dev`, `admin`) instead of `name.domain`.

### DNS first

```shell
dig axfr <domain> @<dns-ip>
dnsenum --dnsserver <dns-ip> --enum -p 0 -s 0 -f <wordlist> <domain>
```

> A zone transfer or DNS brute force gives you names to test as vhosts. See [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/53 DNS/DNS|DNS]].

## After finding one

```shell
echo "<ip> <vhost>" | sudo tee -a /etc/hosts
curl -s http://<vhost> | head
```

> Add the vhost to `/etc/hosts` as soon as you find it, then restart from [[OSCP/TTP/🌐 Web Methodology/Enumeration/Fingerprinting|Fingerprinting]].

## Dangerous Settings

```text
Default vhost answers with a different app   # hidden panel
Server responds to any Host header           # catch-all, harder to filter
Directory listing on a vhost                 # files
Admin panel on a vhost                       # login to attack
```

## Next

| Finding | Go to |
| --- | --- |
| New vhost | `/etc/hosts`, then [[OSCP/TTP/🌐 Web Methodology/Enumeration/Fingerprinting\|Fingerprinting]] |
| Admin panel | [[OSCP/TTP/🧩 Pre-exploitation/Password Attacks/Index\|Password Attacks]] |
| Directory listing | [[Directory & Files\|Directory & Files]] |
| CMS on the vhost | [[CMS WordPress\|CMS WordPress]] |

Tool cheatsheets: [[ffuf|ffuf]] · [[gobuster|gobuster]]

## Seen in

- **WEB02** (Challenge Lab 2 - Relia) — vhost `web02.relia.com` found via anonymous FTP (14020) inside `umbraco.pdf`, together with the credentials `mark:OathDeeplyReprieve91`. The vhost exposes Umbraco 7 on HTTP 14080, exploited with authenticated RCE. See [[OSCP/Challange Labs/Challange 2 - Relia/Penetration Test/External/192.168.X.247 WEB02/Recon/Initial Access|WEB02 Initial Access]].
