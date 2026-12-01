# gobuster

Fast brute-forcer in Go. Modes: `dir`, `vhost`, `dns`, `fuzz`, `s3`, `gcs`, `tftp`.

## Directory brute

```shell
gobuster dir -u http://<ip> -w <wordlist>
gobuster dir -u http://<ip> -w <wordlist> -t 50              # more threads
gobuster dir -u http://<ip> -w <wordlist> -x php,txt         # extensions
gobuster dir -u http://<ip> -w <wordlist> -X ext.txt         # extensions from file
gobuster dir -u http://<ip> -w <wordlist> -s 200,301         # only these codes
gobuster dir -u http://<ip> -w <wordlist> -b 403,404         # exclude these codes
gobuster dir -u http://<ip> -w <wordlist> -k                 # ignore TLS errors
gobuster dir -u http://<ip> -w <wordlist> -o recon/gobuster.txt
gobuster dir -u http://<ip> -w <wordlist> --proxy http://127.0.0.1:8080
```

> **Port**: put it in the URL — `-u http://<ip>:8080`. There is no port flag. Always write the scheme: gobuster only infers it for port `80` (http) and `443` (https), otherwise it fails with `url scheme not specified`.

> `-s` and `-b` are **mutually exclusive**: `-b` defaults to `404`, so to use `-s` you must clear it with `-b ""`.

> Both accept ranges: `-s 200,300-399`, `-b 400-499`.

## Excluding false positives

Wildcard responses (every path returns `200` with the same body) are the main source of noise. Gobuster runs a precheck and aborts with a `WildcardError` telling you to exclude the status code or the length.

```shell
# 1. Measure the wildcard response
curl -s http://<ip>/doesnotexist-<random> | wc -c

# 2. Exclude by body length (ignores status code entirely)
gobuster dir -u http://<ip> -w <wordlist> -xl 1234
gobuster dir -u http://<ip> -w <wordlist> -xl 1234,5678,203-206   # multiple + ranges

# 3. Or exclude by status code
gobuster dir -u http://<ip> -w <wordlist> -b 200,404

# 4. Bypass the precheck (only if you know the target is fine)
gobuster dir -u http://<ip> -w <wordlist> --force
```

> `-xl` is the most reliable filter: soft-404 pages often return `200` with a constant length, so blacklisting `200` would hide real hits.

> If lengths vary slightly (dynamic content, timestamps), compare a few random paths and exclude the whole range, or switch to [[ffuf|ffuf]] `-ac` (auto-calibration).

> `-hl` hides the length column, `-n` hides status codes, `-e` prints full URLs — output cosmetics, not filtering.

## Virtual host brute

```shell
gobuster vhost -u http://<domain> -w <wordlist> --append-domain
gobuster vhost -u http://<domain> -w <wordlist> --append-domain -t 50
gobuster vhost -u http://<ip> --domain <domain> -w <wordlist> --append-domain
```

> `--append-domain` adds the domain to every word. Without it, the wordlist must already contain full hostnames.

> Use the **IP** as `-u` and `--domain <domain>` to append: this avoids DNS resolution of the guessed names.

**False positives in vhost mode**

```shell
# Baseline: size of a non-existent vhost
curl -s -H "Host: doesnotexist.<domain>" http://<ip> | wc -c

gobuster vhost -u http://<ip> --domain <domain> -w <wordlist> --append-domain -xl <size>
gobuster vhost -u http://<ip> --domain <domain> -w <wordlist> --append-domain -xs 404
gobuster vhost -u http://<ip> --domain <domain> -w <wordlist> --append-domain -xl <size> -xh
```

> `-xs` excludes status codes, `-xl` excludes lengths (same syntax as `dir`).

> `-xh` (`--exclude-hostname-length`) adjusts the excluded length by the hostname length — needed when the default vhost echoes the requested hostname in the body, which makes every response a different size.

> Vhost mode refuses to run through an **HTTP proxy on plain `http://`** URLs (Go sends the request to the resolved IP). Use `https://`, drop the proxy, or `--force`.

## DNS brute

```shell
gobuster dns -do <domain> -w <wordlist>
gobuster dns -do <domain> -w <wordlist> --resolver 8.8.8.8:53 -t 50
gobuster dns -do <domain> -w <wordlist> -c                  # also check CNAME
gobuster dns -do <domain> -w <wordlist> -wc                 # force past wildcard DNS
```

> `-do` is `--domain`. `--resolver` sets a custom DNS server (`host` or `host:port`); add `--protocol tcp` if UDP is filtered.

> `-wc` (`--wildcard`) forces the scan to continue when wildcard DNS is detected — results will be noisy, so verify each hit.

## Other modes

```shell
gobuster fuzz -u "http://<ip>/?FUZZ=test" -w <wordlist>
gobuster fuzz -u http://<ip> -H "X-Header: FUZZ" -w <wordlist>
gobuster fuzz -u http://<ip> -m POST -B "user=admin&pass=FUZZ" -w <wordlist>
gobuster fuzz -u "http://<ip>/?id=FUZZ" -w <wordlist> -b 404 -xl <size>
gobuster s3 -w <bucket-names>
gobuster gcs -w <bucket-names>
gobuster tftp -s <ip> -w <wordlist>
```

## Useful flags

```text
-w <wordlist>        wordlist ("-" = stdin)
-u <url>             target URL
-t <n>               threads (default 10)
--delay <dur>        wait between requests per thread (1500ms)
-o <file>            output file
-q / -np / -ne       quiet / no progress / no errors
-x / -X              extensions inline / from file
-s / -b              positive / negative status codes (mutually exclusive)
-xl                  exclude content length (dir, vhost)
-xs                  exclude status code (vhost)
-xh                  adjust excluded length by hostname length (vhost)
--force              skip prechecks
-k                   skip TLS validation
-r                   follow redirects
-H "K: V"            custom header (repeatable)
-c <cookie>          cookies
-U / -P              basic auth user / password
-a / --random-agent  user agent
-m <method>          HTTP method (default GET)
--proxy <url>        http(s) or socks5 proxy
--timeout / --retry  request timeout / retry on timeout
-p / -pd             pattern file / patterns applied to hits
-wo <n>              resume from wordlist offset
--debug              verbose errors
```

## Related

- [[Directory & Files|Directory & Files]]
- [[Virtual Hosts|Virtual Hosts]]
- [[ffuf|ffuf]]
- [[feroxbuster|feroxbuster]]
- [[dirsearch|dirsearch]]
