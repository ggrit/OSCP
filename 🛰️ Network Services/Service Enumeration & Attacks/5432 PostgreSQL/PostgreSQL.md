# PostgreSQL — 5432

## Goal

Version, databases, roles, credentials, command execution. A readable database is loot, not a detail.

## Enumeration

### Footprinting

```shell
nmap <ip> -p 5432 -sV -sC
nmap <ip> -p 5432 --script pgsql*         # all pgsql scripts
```

### Interact

```shell
psql -h <ip> -U <user> -d postgres
psql "host=<ip> port=5432 dbname=postgres user=<user> password=<pass>"
```

```sql
\l                 -- list databases
\c <database>      -- connect
\dt                -- tables
\d <table>         -- table structure
SELECT * FROM <table>;
\du                -- roles
```

### Local configuration (after foothold)

```shell
cat /etc/postgresql/*/main/pg_hba.conf     # authentication rules
cat /etc/postgresql/*/main/postgresql.conf # listen_addresses, port
```

## Attacks

Full list with commands: [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/5432 PostgreSQL/PostgreSQL Attacks|PostgreSQL Attacks]].

| # | Attack | Dedicated note |
|---|--------|----------------|
| 1 | Default credentials | — |
| 2 | Password spraying | [[OSCP/TTP/🧩 Pre-exploitation/Password Attacks/Index\|Password Attacks]] |
| 3 | Hash dump | — |
| 4 | RCE via `COPY ... FROM PROGRAM` | — |
| 5 | File read / write | — |

## Dangerous Settings

```shell
trust              # pg_hba.conf: no password required
listen_addresses = '*'   # listens on every interface
superuser roles    # can run COPY ... FROM PROGRAM
```

## Default credentials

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

## Next

| Finding | Go to |
| --- | --- |
| Credentials in tables | reuse on SSH, SMB, web |
| Superuser role | `COPY ... FROM PROGRAM` → RCE |
| `trust` auth | connect without password |

## Seen in

- **Peppo** (PG Linux) — 5432/tcp `PostgreSQL DB`, exposed through a Docker container (`0.0.0.0:5432->5432/tcp`). Password brute force with `hydra`. [[OSCP/Proving Grounds/Linux/Peppo/Recon|Recon]]

  ```shell
  hydra -l <user> -P <pass.list> <ip> postgres
  ```

- **Nibbles** (PG Linux) — PostgreSQL on non-standard port **5437**, default `postgres:postgres`, then `COPY ... FROM PROGRAM` for RCE. [[OSCP/Proving Grounds/Linux/Nibbles/Postgres|Postgres]]

  ```shell
  psql -h <ip> -p 5437 -U postgres
  ```
