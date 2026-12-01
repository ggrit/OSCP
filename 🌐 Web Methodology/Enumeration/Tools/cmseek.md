# cmseek

## When

The site looks like a CMS but it is not WordPress: Joomla, Drupal, OpenCart, Magento, or an unknown one.

## Goal

Identify the CMS and its version, then enumerate components and users.

## Usage

```shell
cmseek -u http://<ip>
cmseek -u http://<ip> --follow-redirect
cmseek -u http://<ip> -v
```

> `-v` shows the detection steps, useful when the CMS is not recognised. `--follow-redirect` handles sites that redirect to `/index.php`.

```shell
cmseek -u http://<ip> --batch
```

> `--batch` skips the interactive prompt, so it works in a script.

## What it gives you

```text
CMS name and version
admin panel path
robots.txt and readme files
component and plugin versions
```

> The version is the useful part: feed it to `searchsploit` or to the CMS-specific enumeration.

## Next

| Finding | Go to |
| --- | --- |
| WordPress | [[OSCP/TTP/🌐 Web Methodology/Enumeration/CMS WordPress\|CMS WordPress]] |
| Version | [[OSCP/TTP/🌐 Web Methodology/Enumeration/Find Exploit\|Find Exploit]] |
| Admin panel | try default credentials, then [[OSCP/TTP/🌐 Web Methodology/Exploitation/Authentication & Access Control\|Authentication & Access Control]] |
| Upload in the admin panel | [[OSCP/TTP/🌐 Web Methodology/Exploitation/File Upload\|File Upload]] |

## Related

- [[OSCP/TTP/🌐 Web Methodology/Enumeration/Fingerprinting|Fingerprinting]]
- [[OSCP/TTP/🌐 Web Methodology/Enumeration/Tools/whatweb|whatweb]]
- [[OSCP/TTP/🌐 Web Methodology/Enumeration/Tools/wpscan|wpscan]]
