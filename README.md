# Radxa Rock Pi S0 TerrаSync OS Images

This repository contains customized OS images for the **Radxa Rock Pi S0** as part of the TerrаSync project.

## Overview

The Radxa Rock Pi S0 is a compact, ARM-based single-board computer. This repository provides optimized OS images pre-configured for the TerrаSync ecosystem, enabling seamless deployment and management of connected devices.

## About the Radxa Rock Pi S0

- **Processor**: Quad-core ARM Cortex-A55 (up to 1.5 GHz)
- **RAM**: 512MB - 2GB options
- **Storage**: microSD card support
- **Connectivity**: Ethernet, USB, GPIO
- **Form Factor**: Ultra-compact (34 x 34 mm)

[Learn more about Radxa Rock Pi S0](https://wiki.radxa.com/Rock_pi_s0)

## TerrаSync Integration

These images include:
- Pre-installed TerrаSync client software
- Optimized system configurations for resource-constrained environments
- Pre-configured networking and connectivity features
- Security hardening for production deployments

## Getting Started

### Prerequisites

- Radxa Rock Pi S0 device
- microSD card (minimum 8GB recommended)
- Card reader
- Power supply (USB Type-C, 5V)
- Ethernet cable or WiFi adapter (if equipped)

### Installation

1. **Download the Image**
   - Clone or download this repository
   - Extract the OS image file

2. **Flash the Image**
   - Use a tool like `balena Etcher`, `dd`, or `Raspberry Pi Imager`
   - Insert the microSD card into your reader
   - Flash the image to the card

   Example using `dd`:
   ```bash
   sudo dd if=terralync-radxa-rock-pi-s0.img of=/dev/sdX bs=4M status=progress
   sudo sync
   ```

3. **Boot the Device**
   - Insert the microSD card into the Radxa Rock Pi S0
   - Connect power and wait for the device to boot
   - Device should appear on your network automatically

4. **Configure TerrаSync**
   - Access the device via SSH or web interface
   - Complete initial TerrаSync setup and registration
   - Add to your TerrаSync project/workspace

## Configuration

### Default Access Credentials

Please refer to the `SETUP.md` or configuration documentation for initial access credentials.

### Network Configuration

The image comes with DHCP enabled by default. To set a static IP address or configure WiFi, see the network configuration guide.

### Updating

To update the TerrаSync client or system packages:

```bash
ssh user@device-ip
sudo apt update
sudo apt upgrade
```

## Project Repository

For information about the main TerrаSync project, visit:
[TerrаSync Project](https://github.com/TerraVolt-UK)

## Documentation

- [Installation Guide](./docs/INSTALLATION.md) - Detailed installation instructions
- [Configuration Guide](./docs/CONFIGURATION.md) - System and TerrаSync configuration
- [Troubleshooting](./docs/TROUBLESHOOTING.md) - Common issues and solutions
- [Contributing](./CONTRIBUTING.md) - How to contribute to this project

## Support

For issues, questions, or feature requests:
- Open an issue on this repository
- Check existing documentation and guides
- Visit the TerrаSync project repository for general support

## License

[Specify your license here - e.g., MIT, GPL, etc.]

## Contributing

Contributions are welcome! Please see [CONTRIBUTING.md](./CONTRIBUTING.md) for guidelines.

## Changelog

See [CHANGELOG.md](./CHANGELOG.md) for version history and release notes.

---

**Last Updated**: 2026-05-20  
**Status**: Active Development
