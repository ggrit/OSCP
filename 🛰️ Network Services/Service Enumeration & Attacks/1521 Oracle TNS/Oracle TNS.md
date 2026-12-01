# Oracle TNS — 1521

## Goal

SID, version, valid credentials, file upload. A valid SID is loot, not a detail.

## Enumeration

### Footprinting

```shell
nmap <ip> -p 1521 -sV -sC
nmap <ip> -p 1521 --script oracle*        # all oracle scripts
odat.py all -s <ip>                       # try every odat module
```

### SID bruteforce

```shell
nmap <ip> -p 1521 -sV --open --script oracle-sid-brute
```

> Other tools: `hydra`, `odat.py`.

### Interact

```shell
sqlplus <user>/<pass>@<ip>/XE             # login
sqlplus <user>/<pass>@<ip>/XE as sysdba   # try sysdba
```

```sql
select table_name from all_tables;
select * from user_role_privs;
select name, password from sys.user$;     -- password hashes
```

> If `sqlplus` fails with `libsqlplus.so: cannot open`, add the client lib path:
> `sudo sh -c "echo /usr/lib/oracle/12.2/client64/lib > /etc/ld.so.conf.d/oracle-instantclient.conf"; sudo ldconfig`

### Local configuration (after foothold)

```shell
cat $ORACLE_HOME/network/admin/tnsnames.ora
cat $ORACLE_HOME/network/admin/listener.ora
cat $ORACLE_HOME/sqldeveloper/PlsqlExclusionList
```

## Attacks

Full list with commands: [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/1521 Oracle TNS/Oracle TNS Attacks|Oracle TNS Attacks]].

| # | Attack | Dedicated note |
|---|--------|----------------|
| 1 | SID bruteforce | — |
| 2 | Default credentials | — |
| 3 | File upload → webshell | — |
| 4 | Hash extraction | — |

## Dangerous Settings

```shell
# Oracle 9 default password: CHANGE_ON_INSTALL
# Oracle DBSNMP default password: dbsnmp
# Finger service enabled
```

## Next

| Finding | Go to |
| --- | --- |
| Valid SID + creds | `sqlplus`, then `odat` |
| Web root writable | upload a shell |
| Hashes | crack, then reuse |

## Seen in

- No machine in the vault uses Oracle TNS yet. The only reference is `searchsploit -t oracle windows` in [[OSCP/TTP/🌐 Web Methodology/Enumeration/Find Exploit|Find Exploit]], which is not a target.
