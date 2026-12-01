# Git

## When

`/.git/HEAD` returns 200, or you find an exposed repo. After dir brute.

## Goal

Source code, credentials, deleted files, commit history. A `.git` directory is loot, not a detail.

## Check

```shell
curl -s http://<ip>/.git/HEAD
curl -s http://<ip>/.git/config          # remote URL, sometimes creds
curl -s http://<ip>/.git/logs/HEAD       # commit history
```

> `/.git/HEAD` returning `ref: refs/heads/main` means the repo is exposed.

## Dump

```shell
git-dumper http://<ip>/.git <output>
```

```shell
./gitdumper.sh http://<ip>/.git <output>          # 1. dump
./extractor.sh <output> <output-source-code>      # 2. extract
```

> `git-dumper` is the maintained version; `gitdumper.sh` + `extractor.sh` are the older GitTools scripts.

## Parse

```shell
cd <output>
git status                                # what changed in the working tree
git log -p                                # full history, time consuming
git log -p -S "<password>"                # commits that added/removed a string
git log --all --oneline
git show <commit>
git diff <commit1> <commit2>
```

```shell
gitleaks detect --source <dir> -v
gitleaks detect --source <dir> --report-path leaks.json
```

```shell
trufflehog filesystem <dir>
trufflehog git file://<dir>
```

> `gitleaks` and `trufflehog` find secrets in the history: keys, tokens, passwords.

## What to look for

```text
config files            # DB creds, API keys
.env
wp-config.php
connection strings
hardcoded passwords
SSH keys
deleted files           # git log --diff-filter=D --summary
```

```shell
git log --diff-filter=D --summary         # deleted files
git checkout <commit> -- <file>           # restore a deleted file
```

## Next

| Finding | Go to |
| --- | --- |
| Credentials | [[OSCP/TTP/🧩 Pre-exploitation/Password Attacks/Index\|Password Attacks]] |
| Source code | read it: routes, parameters, hidden endpoints |
| SSH key | [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/22 SSH/SSH\|SSH]] |
| DB creds | [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/3306 MySQL/MySQL\|MySQL]] |

## Seen in

- **WEBSRV1** (Assembling the Pieces) — staging script with credentials found in the Git history. [[OSCP/Assembling the Pieces/Beyond/WEBSRV1/Root Enumeration|Root Enumeration]]
