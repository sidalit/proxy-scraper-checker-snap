<div align="center">

<img src="snap/gui/proxy-scraper-checker.png" alt="Proxy Scraper Checker logo" width="128" />

# Proxy Scraper Checker

**Collect and validate HTTP and SOCKS proxy lists**

[![proxy-scraper-checker](https://snapcraft.io/proxy-scraper-checker/badge.svg)](https://snapcraft.io/proxy-scraper-checker)
[![Base: core26](https://img.shields.io/badge/Base-core26-2C8C3C?logo=canonical&logoColor=white)](https://snapcraft.io/core26)
![Confinement: strict](https://img.shields.io/badge/Confinement-strict-2C8C3C)
[![Maintainer: sidaliteir](https://img.shields.io/badge/Maintainer-sidaliteir-2C8C3C?logo=snapcraft&logoColor=white)](https://snapcraft.io/publisher/sidaliteir)
![Architectures: amd64 and arm64](https://img.shields.io/badge/Architectures-amd64%20%7C%20arm64-2C8C3C?logo=linux&logoColor=white)

[Getting Started](#getting-started) · [Configure](#configure) · [Limitations](#limitations) · [Build](#build) · [Support](#support) · [License](#license)

Unofficial snap packaging for [Proxy Scraper Checker](https://github.com/monosans/proxy-scraper-checker), a terminal tool for collecting and checking HTTP and SOCKS proxy lists.

</div>

---

## Getting Started

<a href="https://snapcraft.io/proxy-scraper-checker"><img alt="Get it from the Snap Store" src="https://snapcraft.io/en/dark/install.svg" width="180"></a>

```bash
sudo snap install proxy-scraper-checker
```

Copy the upstream configuration into a writable directory and review its sources and output settings before running.

```bash
mkdir -p ~/proxy-checks
cd ~/proxy-checks
cp /snap/proxy-scraper-checker/current/share/proxy-scraper-checker/config.toml .
proxy-scraper-checker
```

## Configure

There are no `snap set` options.

## Limitations

Keep the configuration and output in an accessible directory under your home folder.

## Build

```bash
git clone https://github.com/sidalit/proxy-scraper-checker-snap.git
cd proxy-scraper-checker-snap
sudo snap install snapcraft --classic
snapcraft pack
```

## Support

- **Installation or snap issues:** [open a packaging issue](https://github.com/sidalit/proxy-scraper-checker-snap/issues).
- **Application bugs:** [report them upstream](https://github.com/monosans/proxy-scraper-checker/issues).

## License

Snap packaging: [MIT](https://github.com/sidalit/proxy-scraper-checker-snap/blob/main/LICENSE).
