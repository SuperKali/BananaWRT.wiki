# BananaWRT Wiki

<div align="center">
  <img src="https://cdn.superkali.me/1113423827479274/bananawrt-logo.png" alt="BananaWRT Logo" width="350px" height="auto">
  <p>
    <a href="https://github.com/SuperKali/BananaWRT/actions/workflows/immortalwrt-builder-stable.yml"><img src="https://img.shields.io/github/actions/workflow/status/SuperKali/BananaWRT/immortalwrt-builder-stable.yml?label=Stable&style=for-the-badge&logo=github" alt="Stable"></a>
    <a href="https://github.com/SuperKali/BananaWRT/actions/workflows/immortalwrt-builder-nightly.yml"><img src="https://img.shields.io/github/actions/workflow/status/SuperKali/BananaWRT/immortalwrt-builder-nightly.yml?label=Nightly&style=for-the-badge&logo=github" alt="Nightly"></a>
  </p>
</div>

**BananaWRT** is a custom firmware distribution based on ImmortalWRT, specifically optimized for the **Banana Pi R3 Mini** hardware with **Fibocom FM350** modem support.

## Quick Links

- [[Installation Guide](https://github.com/SuperKali/BananaWRT/blob/main/installation.md)](https://github.com/SuperKali/BananaWRT/blob/main/installation.md)
- [[Update Methods](https://github.com/SuperKali/BananaWRT/blob/main/update-methods.md)](https://github.com/SuperKali/BananaWRT/blob/main/update-methods.md)
- [[Custom Packages](https://github.com/SuperKali/BananaWRT/blob/main/custom-packages.md)](https://github.com/SuperKali/BananaWRT/blob/main/custom-packages.md)
- [[Troubleshooting](https://github.com/SuperKali/BananaWRT/blob/main/troubleshooting.md)](https://github.com/SuperKali/BananaWRT/blob/main/troubleshooting.md)
- [[FAQ](https://github.com/SuperKali/BananaWRT/blob/main/faq.md)](https://github.com/SuperKali/BananaWRT/blob/main/faq.md)

## Key Features

- **Custom-built for Banana Pi R3 Mini hardware**
- **Optimized support for Fibocom FM350 modem**
- **Enhanced fan control with temperature monitoring**
- **Smart package auto-restoration system**
- **Regular stable & nightly releases**

## Hardware Support

BananaWRT is specially designed for:
- **SoC**: MediaTek MT7986A (Filogic 830)
- **RAM**: 2GB DDR4
- **Storage**: 8GB eMMC + M.2 NVMe SSD support
- **Network**: 2× 2.5GbE ports
- **Wireless**: Wi-Fi 6 (2.4GHz & 5GHz)
- **Modem**: Fibocom FM350 (5G NR) 

## How to Get Started

1. Download the latest release from the [[Releases Page](https://github.com/SuperKali/BananaWRT/releases)](https://github.com/SuperKali/BananaWRT/releases)
2. Follow the [[Installation Guide](https://github.com/SuperKali/BananaWRT/blob/main/installation.md)](https://github.com/SuperKali/BananaWRT/blob/main/installation.md) to install BananaWRT
3. Configure your network and modem settings
4. Enjoy your optimized router experience!

## Update Methods

BananaWRT offers simple update methods:

```bash
# Current versions
banana-update [fota|ota|packages]

# Legacy versions (pre-April 2025)
/bin/sh /scripts/update-script.sh [fota|ota|packages]
```

## Community & Support

- [[GitHub Issues](https://github.com/SuperKali/BananaWRT/issues)](https://github.com/SuperKali/BananaWRT/issues): Report bugs
- [[GitHub Discussions](https://github.com/SuperKali/BananaWRT/discussions)](https://github.com/SuperKali/BananaWRT/discussions): Ask questions
- [[GitHub Releases](https://github.com/SuperKali/BananaWRT/releases)](https://github.com/SuperKali/BananaWRT/releases): Download firmware

## License

BananaWRT is released under the MIT License.