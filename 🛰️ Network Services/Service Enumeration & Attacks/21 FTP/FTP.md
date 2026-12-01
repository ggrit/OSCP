# FTP — 21

## Goal

Banner, anonymous login, writable directories, files. A readable FTP root is loot, not a detail.

## Enumeration

### Footprinting

```shell
nmap <ip> -p 21 -sV -sC                   # banner, version, anonymous login
nmap <ip> -p 21 --script ftp*             # all ftp scripts (ls $(locate nmap/scripts) | grep ftp)
```

### Interact

```shell
ftp <ip>                                  # username=anonymous, empty password
ftp <user>@<ip>
nc -nv <ip> 21                            # raw banner
telnet <ip> 21
openssl s_client -connect <ip>:21 -starttls ftp   # TLS
```

```text
ls / dir            # list remote directory
cd <dir>            # change remote directory
lcd <dir>           # change local directory
get <file>          # download
mget <pattern>      # download multiple
put <file>          # upload
mput <pattern>      # upload multiple
binary / ascii      # transfer mode (binary for archives, ascii for text)
prompt OFF          # no confirmation for mget/mput
passive             # toggle passive mode
status              # current settings
debug / trace       # verbose protocol output
!<cmd>              # run a local command
bye / quit          # exit
```

### Client flags

```shell
ftp -n <ip>                               # no auto login
ftp -i <ip>                               # no prompt on multiple transfers
ftp -s:<file> <ip>                        # run commands from a file
ftp -v <ip>                               # verbose
```

### Download everything

```shell
wget -m --no-passive ftp://anonymous:anonymous@<ip>
```

### Local configuration (after foothold)

```shell
cat /etc/vsftpd.conf | grep -v "#"        # vsftpd settings
cat /etc/ftpusers                         # users without FTP access
```

## Attacks

Full list with commands: [[FTP Attacks|FTP Attacks]].

| # | Attack | Dedicated note |
|---|--------|----------------|
| 1 | Anonymous login | — |
| 2 | Default credentials | — |
| 3 | Readable root → credentials | — |
| 4 | Writable root → webshell | — |
| 5 | Brute force | — |

## Dangerous Settings

```shell
anonymous_enable=YES        # allow anonymous login
anon_upload_enable=YES      # allow anonymous upload
anon_mkdir_write_enable=YES # allow anonymous directory creation
no_anon_password=YES        # do not ask anonymous for password
anon_root=/home/username/ftp # anonymous root directory
write_enable=YES            # allow STOR, DELE, RNFR, RNTO, MKD, RMD, APPE, SITE
```

## Common Vulnerabilities

```shell
# Anonymous login
ftp <ip>                                  # username=anonymous

# Default credentials
anonymous:anonymous
root:root
root:toor
admin:admin
admin:password
ftp:ftp

# Default directories
/var/ftp/
/srv/ftp/
/home/ftp/
```

## TFTP (UDP 69)

```shell
tftp <ip>                                 # no authentication, read and write
```

## Next

| Finding | Go to |
| --- | --- |
| Credentials in files | [[OSCP/TTP/🧩 Pre-exploitation/Password Attacks/Index\|Password Attacks]] |
| Writable web root | webshell |
| Anonymous login | [[FTP Attacks\|FTP Attacks]] |

## Seen in

- **Sybaris** (PG Linux) — anonymous login, `pub` directory empty. [[OSCP/Proving Grounds/Linux/Sybaris/FTP 21|FTP 21]]

  ```shell
  ftp <ip>          # anonymous
  ```

- **WEB02** (Challenge Lab 2 - Relia) — anonymous FTP on non-standard port **14020**, `umbraco.pdf` with credentials and vhost. [[OSCP/Challange Labs/Challange 2 - Relia/Penetration Test/External/192.168.X.247 WEB02/Recon/Initial Access|Initial Access]]

  ```shell
  ftp <ip> 14020
  ```

- **WEB01** (Challenge Lab 2 - Relia) — 21/tcp `vsftpd 3.0.3`, anonymous login allowed. [[OSCP/Challange Labs/Challange 2 - Relia/Penetration Test/External/192.168.X.245 WEB01/Port Scan|Port Scan]]

  ```shell
  nmap <ip> -p 21 -sV -sC
  ```

- **AuthBy** (PG Windows) — `zFTPServer 6.0`, anonymous login, then upload of a PHP shell to the web root. [[OSCP/Proving Grounds/Windows/AuthBy/Reverse Shell|Reverse Shell]]

  ```shell
  ftp <ip>
  put shell.php
  ```

- **SpiderSociety** (PG Linux) — FTP on non-standard port **2121**, `vsftpd 3.0.5`, no anonymous login. [[OSCP/Proving Grounds/Linux/SpiderSociety/Initial Access|Initial Access]]

  ```shell
  ftp -P 2121 <ip>
  ```

## Tool

[[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/21 FTP/FTP|FTP]]
