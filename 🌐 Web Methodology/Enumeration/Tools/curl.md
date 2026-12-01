# curl

## Headers and body

```shell
curl -I http://<ip>                       # headers only
curl -s http://<ip> | head -50            # body, first lines
curl -s -o /dev/null -w "%{http_code} %{size_download}\n" http://<ip>/<path>
curl -s -L http://<ip>                    # follow redirects
curl -s -k https://<ip>                   # ignore TLS errors
```

## Custom headers

```shell
curl -s -H "Host: <vhost>" http://<ip>
curl -s -H "Cookie: PHPSESSID=<id>" http://<ip>/admin
curl -s -H "Authorization: Bearer <token>" http://<ip>/api
```

## Methods and data

```shell
curl -s -X OPTIONS http://<ip>/ -i        # allowed methods (WebDAV)
curl -s -X POST -d "user=admin&pass=test" http://<ip>/login
curl -s -X POST -H "Content-Type: application/json" -d '{"user":"admin"}' http://<ip>/api
curl -s -X PUT --data-binary @shell.aspx http://<ip>/shell.aspx
```

```shell
curl -s -X POST --data-urlencode "q=<payload>" http://<ip>/search
```

> `--data-urlencode` URL-encodes the value before sending. Use it when the payload contains `&`, `+`, `%` or spaces — with plain `-d` those characters break the request and the injection silently fails.

## Files

```shell
curl -s http://<ip>/<file> -o <file>      # download
curl -s -F "file=@shell.php" http://<ip>/upload.php   # multipart upload
```

## Related

- [[OSCP/TTP/🌐 Web Methodology/Enumeration/Fingerprinting|Fingerprinting]]
- [[Virtual Hosts|Virtual Hosts]]
- [[OSCP/TTP/🌐 Web Methodology/Exploitation/File Upload|File Upload]]
