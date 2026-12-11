# Simple Framebuffer Device Tree Overlays - Quick Reference

## Overview

This document provides a quick reference for the simplefb device tree overlays that enable splash screen preservation from U-Boot to Linux kernel on AM62L3-EVM and AM62P5-SK platforms.

## Quick selection guide

### AM62L3-EVM

| Display Type | Overlay File | Usage |
|--------------|--------------|-------|
| DSI | `k3-am62l3-evm-dsi-simplefb.dtbo` | `name_overlays=ti/k3-am62l3-evm-dsi-simplefb.dtbo` |
| HDMI | `k3-am62l3-evm-hdmi-simplefb.dtbo` | `name_overlays=ti/k3-am62l3-evm-hdmi-simplefb.dtbo` |

### AM62P5-SK

| Display Type | Overlay File | DSS Instance | Usage |
|--------------|--------------|--------------|-------|
| DSI | `k3-am62p5-sk-dsi-simplefb.dtbo` | DSS1 | `name_overlays=ti/k3-am62p5-sk-dsi-simplefb.dtbo` |
| HDMI | `k3-am62p5-sk-hdmi-simplefb.dtbo` | DSS0 | `name_overlays=ti/k3-am62p5-sk-hdmi-simplefb.dtbo` |
| OLDI | `k3-am62p5-sk-oldi-simplefb.dtbo` | DSS0 | `name_overlays=ti/k3-am62p5-sk-oldi-simplefb.dtbo` |

## Video port mapping

| Device Tree Port | Video Port | Typical Usage | Clock Reference |
|------------------|------------|---------------|-----------------|
| `port@0` | VP1 | OLDI displays | vp1 clock |
| `port@1` | VP2 | DSI, HDMI (DPI) | vp2 clock |

## Common usage pattern

### Building and installing overlays

```bash
# 1. Build device tree overlays
cd $KERNEL_DIR
make CROSS_COMPILE=aarch64-none-linux-gnu- ARCH=arm64 dtbs

# 2. Copy to boot directory on root partition
sudo cp arch/arm64/boot/dts/ti/k3-<platform>-<display_type>-simplefb.dtbo <path_to_sd_root>/boot/dtb/ti/

# 3. Enable in uEnv.txt (on boot partition)
echo "name_overlays=ti/k3-<platform>-<display_type>-simplefb.dtbo" >> <path_to_sd_boot>/uEnv.txt
```

### Example: Enable DSI on AM62P5-SK

```bash
# Build
make CROSS_COMPILE=aarch64-none-linux-gnu- ARCH=arm64 dtbs

# Install to boot directory on root partition
sudo cp arch/arm64/boot/dts/ti/k3-am62p5-sk-dsi-simplefb.dtbo /media/$USER/rootfs/boot/dtb/ti/

# Configure uEnv.txt on boot partition
echo "name_overlays=ti/k3-am62p5-sk-dsi-simplefb.dtbo" >> /media/$USER/BOOT/uEnv.txt
```

## Power domain configuration

### AM62L3-EVM

| Display Type | Power Domains Required |
|--------------|------------------------|
| DSI | DSS (39), DSI0 (38), DPHY_TX0 (86) |
| HDMI | DSS (39) only |

### AM62P5-SK

| Display Type | Power Domains Required |
|--------------|------------------------|
| DSI | DSS1 (232), DSI0 (231), DPHY_TX0 (238) |
| HDMI | DSS0 (186) only |
| OLDI | DSS0 (186), OLDI0 (243), OLDI1 (244) |

## Multi-DSS architecture (AM62P5)

AM62P5 has two Display Subsystem instances:

- **DSS0**: Handles HDMI and OLDI displays
- **DSS1**: Handles DSI displays

**Critical**: Use the correct overlay for your display type. Using the wrong overlay causes the incorrect DSS instance to manage the display, resulting in:
- Screen corruption
- Display reset during boot
- Failed splash screen handoff

## Troubleshooting

### No Display / Black Screen

1. Check overlay is loaded:
   ```bash
   dmesg | grep -i simplefb
   ```

2. Verify power domains match your display type

3. Confirm `display` property points to correct DSS instance

### Boot Warnings

If you see warnings in `dispc_splash_fini()`, ensure you're using an updated kernel with the TIDSS driver fixes:
- Probe order fix
- WARN_ON fix
- Multi-DSS detection fix 

### Wrong DSS Instance

**Symptoms**: Screen corruption, display resets during boot

**Solution**: Verify you're using the correct overlay:
- DSI → Use DSI overlay (DSS1 on AM62P5)
- HDMI/OLDI → Use HDMI/OLDI overlay (DSS0 on AM62P5)

## Related Documentation

- **U-Boot Splash Screen**: See `source/linux/Foundational_Components/U-Boot/UG-Splash-Screen.rst`
- **Device Tree Overlays**: See `source/linux/How_to_Guides/Target/How_to_enable_DT_overlays_in_linux.rst`
- **Display Drivers**: See `source/linux/Foundational_Components/Kernel/Kernel_Drivers/Display/DSS7.rst`

## Git Repository Locations

- **Overlays**: `arch/arm64/boot/dts/ti/k3-*.dtso`
- **Makefile**: `arch/arm64/boot/dts/ti/Makefile`
- **TIDSS Driver**: `drivers/gpu/drm/tidss/`

## Author Information

**Author**: Rahul Sharma <r-sharma3@ti.com>
**Reviewers**: 
- Devarsh Thakkar <devarsht@ti.com>
- Swamil Jain <s-jain1@ti.com>

**Commit Date Range**: October 27 - November 11, 2026
