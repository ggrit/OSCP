---
aliases: [Web Fingerprinting]
tags: [oscp, recon, web]
---
# Fingerprinting

## When

HTTP is open. Before directory brute.

## Goal

Server, language, CMS, security headers, redirects, default vhost. A version string is what turns a page into an exploit.

## Enumeration

### Headers and title

```shell
curl -I http://<ip>                       # headers only
curl -s http://<ip> | head -50            # first lines of HTML
curl -s http://<ip>/ | grep -iE 'generator|wp-content|csrf|version'
curl -s -I http://<ip> | grep -iE 'server|x-powered-by|set-cookie|x-aspnet|x-generator'
```

> `Server`, `X-Powered-By`, `X-AspNet-Version`, `X-Generator` and cookie names (`PHPSESSID`, `JSESSIONID`, `ASP.NET_SessionId`) identify the stack.

### nmap

```shell
sudo nmap -p 80,443 -sV <ip>
sudo nmap -p 80,443 --script http-title,http-headers,http-server-header,http-enum <ip>
sudo nmap -p 80,443 --script http-methods,http-robots.txt,http-git <ip>
```

### whatweb

```shell
whatweb http://<ip>
whatweb -a 3 http://<ip>                  # aggressive: more plugins, more noise
whatweb -a 3 --log-brief=recon/whatweb.txt http://<ip>
```

### Wappalyzer

Browser extension: https://www.wappalyzer.com/

> Useful for JS frameworks and CMS that leave no header. Not available from the exam shell.

### TLS certificate

```shell
openssl s_client -connect <ip>:443 -servername <host> </dev/null 2>/dev/null | openssl x509 -noout -subject -issuer -dates
```

> The certificate often leaks internal hostnames in the CN or SAN fields.

### Redirects and vhost

```shell
curl -s -I http://<ip> | grep -i location
curl -s -H "Host: doesnotexist.<domain>" http://<ip> | wc -c
```

> A redirect to a hostname, or a different response for a different `Host`, means vhosts: see [[Virtual Hosts|Virtual Hosts]].

## Common signatures

| Header / cookie | Stack |
| --- | --- |
| `Server: Apache/2.4.x` | Apache, version in the banner |
| `Server: nginx/1.x` | nginx |
| `Server: Microsoft-IIS/10.0` | IIS, often ASP.NET |
| `X-Powered-By: PHP/8.x` | PHP |
| `X-AspNet-Version` | ASP.NET |
| `X-Generator: Drupal` | Drupal |
| `PHPSESSID` | PHP |
| `JSESSIONID` | Java (Tomcat, Spring) |
| `ASP.NET_SessionId` | ASP.NET |
| `wp-content` in HTML | WordPress |

## Next

| Finding | Go to |
| --- | --- |
| Title / WordPress CMS | [[CMS WordPress\|CMS WordPress]] |
| Redirect or different Host header | [[Virtual Hosts\|Virtual Hosts]] |
| Directory listing or 403 on a path | [[Directory & Files\|Directory & Files]] |
| Known stack | [[OSCP/TTP/🌐 Web Methodology/Exploitation/Index\|Web Procedure]] |
| Version string | `searchsploit <product> <version>` |
