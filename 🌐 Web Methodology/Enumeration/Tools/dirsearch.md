# dirsearch

Web path discovery.

## Basic

```shell
python3 dirsearch.py -u http://<ip>
python3 dirsearch.py -u http://<ip> -e php,html,js
python3 dirsearch.py -u http://<ip> -e php,html,js -w <wordlist>
python3 dirsearch.py -u http://<ip> -r --max-recursion-depth 3
```

## Useful flags

```text
-u <url>          target
-e <ext>          extensions
-w <wordlist>     custom wordlist
-r                recursive
--max-recursion-depth <n>
-x <code>         exclude status codes
-t <n>            threads
--proxy <url>     proxy (Burp)
-o <file>         save output
```

## Related

- [[Directory & Files|Directory & Files]]
- [[gobuster|gobuster]]
- [[feroxbuster|feroxbuster]]
