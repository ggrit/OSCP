# git-dumper

Dump an exposed `.git` repository from a website.

## Basic

```shell
git-dumper http://<ip>/.git <output>
```

## After the dump

```shell
cd <output>
git log -p
git log -p -S "<password>"
gitleaks detect --source . -v
```

> Older GitTools scripts: `gitdumper.sh` + `extractor.sh`.

## Related

- [[OSCP/TTP/🌐 Web Methodology/Enumeration/Git|Git]]
- [[Directory & Files|Directory & Files]]
