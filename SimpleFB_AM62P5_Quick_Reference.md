# AM62P5-SK Simple Framebuffer Overlays - Quick Reference

## Overview

Simple-framebuffer device tree overlays for AM62P5-SK enable splash screen preservation from U-Boot to Linux kernel. AM62P5 has two DSS instances requiring display-specific overlays.

## Available Overlays

### DSI Overlay
   - File: `k3-am62p5-sk-dsi-simplefb.dtso`
   - Power domains: DSS1 (232), DSI0 (231), DPHY_TX0 (238)
   - Clocks: DSS1 fck (232:8), VP2 (232:4)
   - DSS Instance: DSS1

### HDMI Overlay
   - File: `k3-am62p5-sk-hdmi-simplefb.dtso`
   - Power domains: DSS0 (186)
   - Clocks: DSS0 fck (186:6), VP2 (186:2)
   - DSS Instance: DSS0

### OLDI Overlay
   - File: `k3-am62p5-sk-oldi-simplefb.dtso`
   - Power domains: DSS0 (186), OLDI0 (243), OLDI1 (244)
   - Clocks: DSS0 fck (186:6), VP1
   - DSS Instance: DSS0

## Quick Selection Guide

| Display Type | Overlay File | DSS Instance | Usage |
|--------------|--------------|--------------|-------|
| DSI | `k3-am62p5-sk-dsi-simplefb.dtbo` | DSS1 | `name_overlays=ti/k3-am62p5-sk-dsi-simplefb.dtbo` |
| HDMI | `k3-am62p5-sk-hdmi-simplefb.dtbo` | DSS0 | `name_overlays=ti/k3-am62p5-sk-hdmi-simplefb.dtbo` |
| OLDI | `k3-am62p5-sk-oldi-simplefb.dtbo` | DSS0 | `name_overlays=ti/k3-am62p5-sk-oldi-simplefb.dtbo` |

## Multi-DSS Architecture

AM62P5 has two Display Subsystem instances:

- **DSS0**: Handles HDMI and OLDI displays
- **DSS1**: Handles DSI displays

**Critical**: Use the correct overlay for your display type.

## Video Port Mapping

| Device Tree Port | Video Port | Typical Usage |
|------------------|------------|---------------|
| `port@0` | VP1 | OLDI displays |
| `port@1` | VP2 | DSI, HDMI (DPI) |

## Usage Pattern

```bash
# Build device tree overlays
cd $KERNEL_DIR
make CROSS_COMPILE=aarch64-none-linux-gnu- ARCH=arm64 dtbs

# Copy to boot directory on root partition
sudo cp arch/arm64/boot/dts/ti/k3-am62p5-sk-dsi-simplefb.dtbo <path-to-sd-root>/boot/dtb/ti/

# Enable in uEnv.txt (on boot partition)
echo "name_overlays=ti/k3-am62p5-sk-dsi-simplefb.dtbo" >> <path-to-sd-boot>/uEnv.txt
```

## Power Domain Configuration

| Display Type | Power Domains Required |
|--------------|------------------------|
| DSI | DSS1 (232), DSI0 (231), DPHY_TX0 (238) |
| HDMI | DSS0 (186) only |
| OLDI | DSS0 (186), OLDI0 (243), OLDI1 (244) |

## Author

**Author**: Rahul Sharma <r-sharma3@ti.com>  
**Reviewers**: Devarsh Thakkar <devarsht@ti.com>, Swamil Jain <s-jain1@ti.com>
