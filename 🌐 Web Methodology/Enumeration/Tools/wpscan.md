# wpscan

## Update

```shell
wpscan --update
```

## Enumerate

```shell
wpscan --url http://<ip> --enumerate u
wpscan --url http://<ip> --enumerate ap --plugins-detection aggressive
wpscan --url http://<ip> --enumerate at
wpscan --url http://<ip> --enumerate u,ap,at --plugins-detection aggressive
```

```text
u    users
p    popular plugins
vp   vulnerable plugins
ap   all plugins
t    popular themes
vt   vulnerable themes
at   all themes
```

> `vp` and `vt` need a WPScan API token (`--api-token <token>`).

## Password attack

```shell
wpscan --url http://<ip> --passwords <wordlist> -U <user>
wpscan --url http://<ip> --passwords <wordlist> -U <user1>,<user2>
```

## Useful flags

```text
--url <url>              target
--enumerate <list>       what to enumerate
--plugins-detection aggressive
--passwords <wordlist>   brute force
-U <user>                user(s) to attack
--api-token <token>      vulnerability data
--stealthy               less noise
-o <file>                save output
```

## Related

- [[CMS WordPress|CMS WordPress]]
- [[OSCP/TTP/🧩 Pre-exploitation/Password Attacks/Index|Index]]
