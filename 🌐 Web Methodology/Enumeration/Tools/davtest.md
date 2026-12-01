# davtest

Test a WebDAV server: which methods are allowed and which file types are executed.

## Basic

```shell
davtest -url http://<ip>/
davtest -url http://<ip>/ -sendbd auto
davtest -url http://<ip>/ -uploadfile shell.aspx -uploadloc shell.aspx
```

## Useful flags

```text
-url <url>         target
-sendbd auto       send backdoors for every extension
-uploadfile <file> file to upload
-uploadloc <path>  where to upload it
-auth <user:pass>  credentials
```

> `-sendbd auto` shows which extensions are executed (`.php`, `.asp`, `.aspx`, `.jsp`). That is the fastest way to know if an upload gives code execution.

## Related

- [[IIS|IIS]]
- [[Cadaver|cadaver]]
- [[OSCP/TTP/🌐 Web Methodology/Exploitation/File Upload|File Upload]]
