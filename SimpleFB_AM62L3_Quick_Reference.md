# AM62L3-EVM Simple Framebuffer Overlays - Quick Reference

## Overview

Simple-framebuffer device tree overlays for AM62L3-EVM enable splash screen preservation from U-Boot to Linux kernel.

## Available overlays

### DSI overlay
   - File: `k3-am62l3-evm-dsi-simplefb.dtso`
   - Power domains: DSS (39), DSI0 (38), DPHY_TX0 (86)
   - Clocks: DSS fck (162), VP1 (161)

### HDMI overlay
   - File: `k3-am62l3-evm-hdmi-simplefb.dtso`
   - Power domains: DSS (39) only
   - Clocks: DSS fck (162), VP1 (161)

## Quick selection guide

| Display Type | Overlay File | Usage |
|--------------|--------------|-------|
| DSI | `k3-am62l3-evm-dsi-simplefb.dtbo` | `name_overlays=ti/k3-am62l3-evm-dsi-simplefb.dtbo` |
| HDMI | `k3-am62l3-evm-hdmi-simplefb.dtbo` | `name_overlays=ti/k3-am62l3-evm-hdmi-simplefb.dtbo` |

## Usage pattern

```bash
# Build device tree overlays
cd $KERNEL_DIR
make CROSS_COMPILE=aarch64-none-linux-gnu- ARCH=arm64 dtbs

# Copy to boot directory on root partition
sudo cp arch/arm64/boot/dts/ti/k3-am62l3-evm-dsi-simplefb.dtbo <path-to-sd-root>/boot/dtb/ti/

# Enable in uEnv.txt (on boot partition)
echo "name_overlays=ti/k3-am62l3-evm-dsi-simplefb.dtbo" >> <path-to-sd-boot>/uEnv.txt
```

## Power domain configuration

| Display Type | Power Domains Required |
|--------------|------------------------|
| DSI | DSS (39), DSI0 (38), DPHY_TX0 (86) |
| HDMI | DSS (39) only |

## Author

**Author**: Rahul Sharma <r-sharma3@ti.com>
