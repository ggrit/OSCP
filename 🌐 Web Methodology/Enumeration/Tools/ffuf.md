# ffuf

## Directory brute

```shell
ffuf -w <wordlist> -u http://<ip>/FUZZ
ffuf -w <wordlist> -u http://<ip>/FUZZ -e .php,.txt,.bak
ffuf -w <wordlist> -u http://<ip>/FUZZ -fc 404              # filter status code
ffuf -w <wordlist> -u http://<ip>/FUZZ -fs <size>           # filter response size
ffuf -w <wordlist> -u http://<ip>/FUZZ -ac                  # auto-calibrate
ffuf -w <wordlist> -u http://<ip>/FUZZ -mc 200,301,302,403  # match only these
```

## Virtual host

```shell
# size of a miss
curl -s -H "Host: doesnotexist.<domain>" http://<ip> | wc -c

ffuf -c -w <wordlist> -u http://<ip> -H "Host: FUZZ.<domain>" -fs <size>
ffuf -w <wordlist> -u http://<ip>/ -H "Host: FUZZ.<domain>" -ac
ffuf -c -w <wordlist> -u http://<ip>/ -H "Host: FUZZ" -fs <size>   # short names
```

## Parameter fuzzing

```shell
ffuf -w <wordlist> -u "http://<ip>/page.php?FUZZ=test" -fs <size>
ffuf -w <wordlist> -u "http://<ip>/page.php?FUZZ=../../../../etc/passwd" -fs <size>
```

## Useful flags

```text
-w <wordlist>     wordlist
-u <url>          target, FUZZ is the placeholder
-H "Header: ..."  custom header (Host, Cookie, Authorization)
-X POST           method
-d "a=FUZZ"       POST body
-e .php,.txt      extensions
-fc / -fs / -fw   filter by code / size / words
-mc / -ms         match by code / size
-ac               auto-calibrate filters
-c                colour
-o <file> -of json   save output
```

## Related

- [[Directory & Files|Directory & Files]]
- [[Virtual Hosts|Virtual Hosts]]
- [[gobuster|gobuster]]
- [[feroxbuster|feroxbuster]]
