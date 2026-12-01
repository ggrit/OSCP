---
aliases: [Directory Enumeration, Dir Bruteforce, dir brute]
tags: [oscp, recon, web]
---
# Directory & Files

## Goal

Hidden paths, backups, panels, upload, `.git`, config files. A 200 on a backup file is loot, not a detail.

## Manual before brute

```text
/robots.txt
/sitemap.xml
/.git/HEAD
/favicon.ico
/server-status
/.htaccess
/crossdomain.xml
```

```shell
curl -s http://<ip>/robots.txt
curl -s http://<ip>/sitemap.xml
curl -s http://<ip>/.git/HEAD
curl -s -I http://<ip>/server-status
```

Comments and JS in source: [[OSCP/TTP/🌐 Web Methodology/Enumeration/Index|Enumeration]]

## Brute

Default wordlists:

```text
/usr/share/seclists/Discovery/Web-Content/common.txt
/usr/share/seclists/Discovery/Web-Content/raft-medium-directories.txt
/usr/share/seclists/Discovery/Web-Content/raft-medium-files.txt
/usr/share/seclists/Discovery/Web-Content/DirBuster-2007_directory-list-2.3-medium.txt
```

```shell
gobuster dir -u http://<ip> -w <wordlist> -t 50 -x php,txt,html,bak,old,zip
gobuster dir -u http://<ip> -w <wordlist> -s 200,204,301,302,403
gobuster dir -u http://<ip> -w <wordlist> -k -o recon/gobuster.txt

feroxbuster -u http://<ip> -w <wordlist> -x php,txt,html,bak
python3 dirsearch.py -u http://<ip> -e php,html,js,txt -r --max-recursion-depth 3
```

> Start with a small list (`common.txt`), then a bigger one only if nothing turns up. `-x` extensions matter more than list size.

Tools: [[gobuster|gobuster]] · [[ffuf|ffuf]] · [[feroxbuster|feroxbuster]] · [[dirsearch|dirsearch]]

### Extensions worth trying

```text
php, php5, phtml, phar, asp, aspx, jsp, jspx
txt, html, htm, js, json, xml
bak, old, orig, save, swp, tmp, copy
zip, tar, tar.gz, tgz, 7z, sql, db
```

## Files worth checking

```text
/.git/HEAD              # source code
/.git/config            # remote URL, sometimes creds
/.svn/entries
/.env                   # creds, API keys
/.env.bak
/config.php
/config.php.bak
/config.inc.php
/settings.php
/wp-config.php          # WordPress
/web.config             # IIS, connection strings
/appsettings.json       # .NET
/application.properties # Spring
/backup.zip
/backup.sql
/db.sql
/dump.sql
/.htaccess
/.htpasswd
/phpinfo.php
/server-status
/Thumbs.db              # Windows, lists file names in a directory
/composer.json          # PHP dependencies and versions
/package.json           # JS dependencies
/.well-known/security.txt
```

> `Thumbs.db` is often overlooked: it lists the files in a directory, which gives you names to request directly.

## Next

| Finding | Go to |
| --- | --- |
| `.git` | [[OSCP/TTP/🌐 Web Methodology/Enumeration/Git\|Git]] |
| WordPress | [[CMS WordPress\|CMS WordPress]] |
| upload / file manager | [[OSCP/TTP/🌐 Web Methodology/Exploitation/File Upload\|File Upload]] |
| `page=` / `file=` parameter | [[OSCP/TTP/🌐 Web Methodology/Exploitation/File Inclusion\|File Inclusion]] |
| login | [[OSCP/TTP/🧩 Pre-exploitation/Password Attacks/Index\|Password Attacks]] |
| backup / config file | creds → reuse on SSH, SMB, DB |

Tools: [[gobuster|gobuster]] · [[ffuf|ffuf]] · [[feroxbuster|feroxbuster]] · [[dirsearch|dirsearch]]
