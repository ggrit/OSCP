# IIS

> WebDAV is an HTTP extension, not an IIS feature: it can run on Apache or nginx too. On IIS it is the most common way to upload files, so it is covered here.

## When

`Server: Microsoft-IIS/x.x` in the headers, or an ASP.NET cookie (`ASP.NET_SessionId`).

## Goal

Version, virtual directories, WebDAV, config files, writable paths. A readable `web.config` is loot, not a detail.

## Enumeration

### Fingerprint

```shell
curl -I http://<ip>
curl -s http://<ip>/ | head -50
```

```shell
nmap <ip> -p 80,443 -sV --script http-enum,http-headers
whatweb http://<ip>
```

> `X-Powered-By: ASP.NET`, `X-AspNet-Version` and `ASP.NET_SessionId` confirm ASP.NET.

### WebDAV

```shell
nmap <ip> -p 80,443 --script http-webdav-scan
curl -X OPTIONS http://<ip>/ -i          # look for DAV in Allow
davtest -url http://<ip>/
cadaver http://<ip>/
```

> `Allow: OPTIONS, TRACE, GET, HEAD, POST, PUT, DELETE, COPY, MOVE` with `DAV` means WebDAV is enabled.

> `http-iis-webdav-vuln` is not a standard nmap script: it ships with the `nmap-vulners`/`vuln` script set or must be downloaded. If it is missing, use `http-webdav-scan` and `searchsploit`.

### Files to check

```text
/web.config              # connection strings, creds
/web.config.bak
/global.asax
/bin/                    # compiled DLLs
/App_Data/               # databases, configs
/App_Code/
/elmah.axd               # error log, paths and stack traces
/trace.axd               # request trace
/iisstart.htm            # default page
/aspnet_client/
```

```shell
curl -s http://<ip>/web.config
curl -s http://<ip>/elmah.axd
curl -s http://<ip>/trace.axd
```

### Local files (after foothold)

```text
C:\inetpub\wwwroot\                      # default web root
C:\inetpub\wwwroot\web.config
C:\Windows\System32\inetsrv\config\applicationHost.config
C:\Windows\System32\inetsrv\config\administration.config
C:\inetpub\logs\LogFiles\                # access logs
```

> `applicationHost.config` lists every site, binding and physical path.

## Attacks

### 1. WebDAV upload

If WebDAV allows `PUT` and executes ASP/ASPX:

```shell
cadaver http://<ip>/
put shell.aspx
curl http://<ip>/shell.aspx
```

```shell
davtest -url http://<ip>/ -uploadfile shell.aspx -uploadloc shell.aspx
```

> `.aspx` may be blocked: try `.asp`, `.asa`, `.cer`, `.config`.

### 2. Short name (8.3) disclosure

```shell
nmap <ip> -p 80 --script http-iis-short-name-brute
```

> Leaks short names of files and directories, useful to find hidden paths.

### 3. WebDAV / IIS vulnerabilities

```shell
nmap <ip> -p 80 --script http-webdav-scan
searchsploit "Microsoft IIS" <version>
```

> CVE-2017-7269 (WebDAV `PROPFIND` buffer overflow) only on IIS 6.0 / Windows Server 2003.

### 4. Writable web root

If you can write to `C:\inetpub\wwwroot` (SMB, FTP, upload), drop an ASPX shell and browse to it.

## Dangerous Settings

```text
WebDAV enabled with PUT            # upload a shell
Directory browsing enabled         # list files
Detailed errors / trace.axd        # paths and stack traces
web.config readable                # connection strings
Application Pool identity          # often high privileges
```

## Next

| Finding | Go to |
| --- | --- |
| ASPX upload | [[OSCP/TTP/🌐 Web Methodology/Exploitation/File Upload\|File Upload]] |
| `web.config` creds | [[OSCP/TTP/🧩 Pre-exploitation/Password Attacks/Index\|Password Attacks]] |
| SMB write to wwwroot | [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/139,445 SMB/SMB\|SMB]] |
| WebDAV client | [[Cadaver\|Cadaver]] |
