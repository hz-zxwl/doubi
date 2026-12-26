# SSRMU Debian 12

This branch keeps the original SSR multi-user code and adds Debian 12 / Python 3.11 compatibility.

## Install

```bash
wget -N --no-check-certificate https://raw.githubusercontent.com/hz-zxwl/doubi/debian12/ssrmu.sh
chmod +x ssrmu.sh
bash ssrmu.sh
```

The installer:
- Installs Python 3 on Debian when needed and creates the `python` command.
- Downloads the `debian12` branch of `hz-zxwl/shadowsocksr`.
- Applies the `collections.abc.MutableMapping` compatibility alias required by this legacy SSR code on Python 3.10+.
- Runs a Python import check before continuing.

The original `master` branch is left unchanged. This branch is a compatibility copy; validate on a fresh test VPS before production use.
