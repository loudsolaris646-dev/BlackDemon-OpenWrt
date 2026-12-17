# BlackDemon OpenWrt Firmware

Custom OpenWrt firmware for **Cudy WBR3000UAX** (MediaTek MT7981B / filogic).

## Features

- Branded as BlackDemon
- Xray-core with selective routing: blocked sites via VPN, everything else direct
- Subscription management and activation linked to Remnawave panel (srv-data-sync.pro)
- Auto-update of firmware from `router.blackdemon.online`
- Minimal packages, auto-configuration on first boot

## Hardware

- SoC: MediaTek MT7981B
- Target: `mediatek/filogic`
- Profile: `cudy_wbr3000uax-v1`
- Installation often requires UART + TFTP (factory bootloader is locked)

## Building the firmware

Full binary compilation is not performed in this repository. Use official OpenWrt Image Builder or full source build on a powerful machine.

### Using Image Builder (recommended for quick custom images)

1. Download Image Builder for your OpenWrt version (24.10 or 25.12):
   ```bash
   wget https://downloads.openwrt.org/releases/24.10.x/targets/mediatek/filogic/openwrt-imagebuilder-24.10.x-mediatek-filogic.Linux-x86_64.tar.zst
   tar -xf openwrt-imagebuilder-*.tar.zst
   cd openwrt-imagebuilder-*
   ```

2. Prepare custom files (copy from this repo `files/` directory into Image Builder `files/`):
   - Place scripts, uci-defaults, xray configs, etc.

3. Build:
   ```bash
   make image PROFILE="cudy_wbr3000uax-v1" \
     PACKAGES="xray-core luci luci-ssl curl jq ca-bundle kmod-nft-tproxy -ppp -ppp-mod-pppoe" \
     FILES="files/"
   ```

Adjust packages as needed. Remove unnecessary ones to keep the image small.

### Full source build

Clone OpenWrt, add the device support if not yet upstream, include custom feeds/packages, and compile.

## Repository structure

- `files/` — overlay files that go into the rootfs (scripts, configs, uci-defaults)
- `scripts/` — helper scripts for building and packaging
- `luci-app-blackdemon/` — (planned) LuCI app for subscription management

## Subscription & Routing

See `files/etc/xray/` and scripts for generating config from Remnawave subscription URL.

Blocked domains/IPs are routed through the proxy outbound; rest go direct using Xray routing rules + geosite.

## Auto-update

Script in `files/usr/bin/blackdemon-update` checks `https://router.blackdemon.online` for new images.

## Disclaimer

This is a template and set of scripts. You must build and test the firmware yourself. Flashing custom firmware can brick the device. Always have UART access for recovery.

Remnawave integration assumes you control the panel at srv-data-sync.pro and can provide subscription URLs.
