# feroxbuster

Recursive web content discovery.

## Basic

```shell
feroxbuster -u http://<ip> -w <wordlist>
feroxbuster -u http://<ip> -w <wordlist> -x php,html,js,txt
feroxbuster -u http://<ip> -w <wordlist> -t 64 -r
feroxbuster -u http://<ip> -w <wordlist> -k -o recon/ferox.txt
```

## Useful flags

```text
-x <ext>          extensions (php, html, js, txt, bak)
-t <n>            threads
-r                recursive
-d <n>            recursion depth
-k                ignore TLS errors
-n                no recursion (single level)
-C <code>         filter status code
-S <size>         filter response size
-o <file>         save output
--proxy <url>     proxy (Burp)
```

## Related

- [[Directory & Files|Directory & Files]]
- [[gobuster|gobuster]]
- [[ffuf|ffuf]]
- [[dirsearch|dirsearch]]
