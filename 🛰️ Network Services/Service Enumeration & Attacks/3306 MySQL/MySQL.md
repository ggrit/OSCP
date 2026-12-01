# MySQL — 3306

## Goal

Version, databases, users, hashes, file read/write. A readable database is loot, not a detail.

## Enumeration

### Footprinting

```shell
nmap <ip> -p 3306 -sV -sC
nmap <ip> -p 3306 --script mysql*         # all mysql scripts
```

### Interact

```shell
mysql -u <user> -p<pass> -h <ip>
mysql -u <user> -h <ip>                   # no password
mysql -u <user> -p<pass> -h <ip> -e "show databases;"
```

```sql
select version();                         -- version and OS
show databases;
use <database>;
show tables;
show columns from <table>;
select * from <table>;
select * from <table> where <column> = "<string>";
```

> Full command list: [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/3306 MySQL/MySQL Commands|MySQL Commands]].

### Important schemas

```text
information_schema    -- metadata: tables, columns, users
mysql                 -- users and privileges
performance_schema    -- runtime metrics
```

### Local configuration (after foothold)

```shell
cat /etc/mysql/mysql.conf.d/mysqld.cnf | grep -v "#" | sed -r '/^\s*$/d'
```

## Attacks

Full list with commands: [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/3306 MySQL/MySQL Attacks|MySQL Attacks]].

| # | Attack | Dedicated note |
|---|--------|----------------|
| 1 | Default / empty root password | — |
| 2 | Password spraying | [[OSCP/TTP/🧩 Pre-exploitation/Password Attacks/Index\|Password Attacks]] |
| 3 | Hash dump | — |
| 4 | File read / write (`LOAD_FILE`, `INTO OUTFILE`) | — |
| 5 | UDF → RCE | — |

## Dangerous Settings

```shell
user              # OS user the MySQL service runs as
password          # password for the MySQL user
admin_address     # IP for the administrative interface
debug             # debugging settings
sql_warnings      # warnings on single-row INSERT
secure_file_priv  # limits import/export operations
```

## Next

| Finding | Go to |
| --- | --- |
| Credentials in tables | reuse on SSH, SMB, web |
| `FILE` privilege | read files, write a webshell |
| `root` with weak password | full DB control |

## Seen in

- **Slort** (PG Windows) — 3306/tcp `MariaDB 10.3.24 or later (unauthorized)`, XAMPP on the same host. [[OSCP/Proving Grounds/Windows/Slort/Port Scan|Port Scan]]

  ```shell
  nmap <ip> -p 3306 -sV -sC
  ```

- **Snookums** (PG Linux) — 3306/tcp `MySQL (unauthorized)`, 33060/tcp `mysqlx`. Local `root` login after the foothold, then `show databases` and `select * from users`. [[OSCP/Proving Grounds/Linux/Snookums/Enumeration MySQL|Enumeration MySQL]]

  ```shell
  mysql -u root -p<pass>
  show databases;
  select * from users;
  ```

- **Apex** (PG) — 3306/tcp `MariaDB 5.5.5-10.1.48`, `mysql-info` exposes version and auth plugin. [[OSCP/Proving Grounds/Untitled/Apex|Apex]]

  ```shell
  nmap <ip> -p 3306 -sV -sC
  ```

- **ZenPhoto** (PG Linux) — MySQL credentials in `zp-config.php`, then local `mysql -u root -p<pass>`. [[OSCP/Proving Grounds/Linux/ZenPhoto/Enumeration Post|Enumeration Post]]

  ```shell
  mysql -u root -p<pass>
  ```
