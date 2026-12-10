# Simple Framebuffer Device Tree Overlays - Technical Design Document

## Document Information

**Author**: Rahul Sharma <r-sharma3@ti.com>  
**Date**: November 2026  
**Platforms**: AM62L3-EVM, AM62P5-SK  
**Component**: Linux Kernel Device Tree, TIDSS Display Driver  

## Executive Summary

This document describes the design, implementation, and rationale for simple-framebuffer (simplefb) device tree overlays that enable flicker-free splash screen handoff from U-Boot to Linux kernel on AM62L3 and AM62P5 platforms. The implementation addresses critical issues in multi-DSS systems and provides a flexible, display-specific configuration mechanism.

## Background

### Problem Statement

Prior to this implementation, splash screen handoff on AM62L3 and AM62P5 platforms had several issues:

1. **Hardcoded Framebuffer Configuration**: The base device tree contained a single framebuffer configuration that couldn't accommodate different display types (DSI, HDMI, OLDI) with their specific power domain and clock requirements.

2. **Multi-DSS Detection Issues**: On AM62P5 with two DSS instances (DSS0 and DSS1), the TIDSS driver would incorrectly detect simplefb for all DSS instances, causing:
   - DSS0 (idle) to find and remove the framebuffer
   - DSS1 (active with bootloader display) to reset the display
   - Screen corruption during Linux boot

3. **Incorrect Clock Configuration**: Initial implementations used incorrect video port clocks, not matching the actual hardware connections.

4. **Probe Order Issues**: The TIDSS driver's probe sequence called `check_for_simplefb_device()` after `dispc_init()`, causing display hardware reset before simplefb detection.

### Design Goals

1. **Flexible Configuration**: Support multiple display types (DSI, HDMI, OLDI) with display-specific overlays
2. **Multi-DSS Support**: Correctly handle SoCs with multiple DSS instances
3. **Flicker-Free Handoff**: Maintain continuous display from U-Boot through Linux kernel initialization
4. **Power Efficiency**: Properly manage power domains for each display type
5. **Maintainability**: Clear separation between base DTS and display-specific configuration

## Architecture

### System Overview

```
U-Boot                          Linux Kernel
--------                        -------------
  |                                  |
  | Initialize Display               |
  | (DSI/HDMI/OLDI)                  |
  |                                  |
  | Create Framebuffer               |
  | (Address, Format, etc)           |
  |                                  |
  | Load simplefb DT overlay         |
  | (Display-specific)               |
  |                                  |
  +--------------------------------->| Parse DT
                                     | Detect simplefb
                                     | Identify correct DSS
                                     | Preserve power domains
                                     | 
                                     | TIDSS probe
                                     | - Skip hardware reset
                                     | - Take over framebuffer
                                     | - Maintain display state
                                     |
                                     | Display server starts
                                     | (Weston/X11)
```

### Component Architecture

#### 1. Device Tree Overlays

Device tree overlays are runtime-loaded fragments that extend the base device tree. For simplefb, overlays inject a `framebuffer@0` node into the `/chosen` node with display-specific configuration.

**Key Properties**:
- `compatible = "simple-framebuffer"`: Identifies the node as a simple framebuffer
- `power-domains`: Lists all power domains that must remain active
- `clocks`: Lists all clocks required for the display pipeline
- `display`: Points to the DSS instance managing this display
- `status = "disabled"`: U-Boot enables this after initializing the display
- `bootph-all`: Ensures the node is available in all boot phases

#### 2. Power Domain Management

Power domains are critical for maintaining display continuity. When the kernel boots, it performs power domain cleanup, disabling unused domains. The simplefb node's `power-domains` property prevents premature power-down of display-related domains.

**Power Domain Requirements by Display Type**:

| Display | DSS | Display-Specific | Rationale |
|---------|-----|------------------|-----------|
| DSI | DSS/DSS1 | DSI0, DPHY_TX0 | DSI controller and PHY are separate power domains |
| HDMI | DSS/DSS0 | None | HDMI bridge (SII9022) is externally powered |
| OLDI | DSS0 | OLDI0, OLDI1 | OLDI transmitters have dedicated power domains |

#### 3. Clock Configuration

Clocks must match the actual hardware connections. The DSS has multiple video ports (VP), each with its own clock.

**Clock Requirements**:
- **DSS Functional Clock (fck)**: Main DSS clock, always required
- **Video Port Clock**: Depends on which VP the display connects to
  - VP1 → `vp1` clock (typically OLDI)
  - VP2 → `vp2` clock (typically DSI, HDMI)

**Device Tree Port Mapping**:
```
dss_ports {
    port@0 {  /* Corresponds to VP1 */
        oldi_output: endpoint { ... };
    };
    
    port@1 {  /* Corresponds to VP2 */
        dsi_output: endpoint { ... };
        dpi_output: endpoint { ... };  /* HDMI */
    };
};
```

## Implementation Details

### AM62L3-EVM Implementation

AM62L3 has a single DSS instance. Implementation is straightforward with separate overlays for DSI and HDMI.

#### DSI Overlay

**File**: `arch/arm64/boot/dts/ti/k3-am62l3-evm-dsi-simplefb.dtso`

```dts
/dts-v1/;
/plugin/;

&{/chosen} {
    framebuffer0: framebuffer@0 {
        compatible = "simple-framebuffer";
        power-domains = <&scmi_pds 39>,   /* DSS */
                        <&scmi_pds 38>,   /* DSI0 */
                        <&scmi_pds 86>;   /* DPHY_TX0 */
        clocks = <&scmi_clk 162>,         /* DSS fck */
                 <&scmi_clk 161>;         /* DSS vp1 */
        display = <&dss>;
        status = "disabled";
        bootph-all;
    };
};
```

**Design Decisions**:
1. **Power Domains**: Includes DSS, DSI controller, and DPHY transmitter
2. **Clocks**: DSS functional clock and VP1 clock
3. **SCMI Protocol**: Uses SCMI (System Control and Management Interface) for power domain and clock management

#### HDMI Overlay

**File**: `arch/arm64/boot/dts/ti/k3-am62l3-evm-hdmi-simplefb.dtso`

```dts
/dts-v1/;
/plugin/;

&{/chosen} {
    framebuffer0: framebuffer@0 {
        compatible = "simple-framebuffer";
        power-domains = <&scmi_pds 39>;   /* DSS only */
        clocks = <&scmi_clk 162>,         /* DSS fck */
                 <&scmi_clk 161>;         /* DSS vp1 */
        display = <&dss>;
        status = "disabled";
        bootph-all;
    };
};
```

**Design Decisions**:
1. **Single Power Domain**: Only DSS power domain needed; HDMI bridge is externally powered
2. **VP1 Clock**: HDMI uses VP1 on AM62L3

### AM62P5-SK Implementation

AM62P5 has two DSS instances, requiring careful management to ensure the correct DSS handles each display type.

#### Multi-DSS Architecture

```
AM62P5 Display Subsystem Architecture
--------------------------------------

DSS0 (ID: 186)                DSS1 (ID: 232)
├─ VP1 → OLDI                 ├─ VP1 → (unused)
└─ VP2 → HDMI (DPI)           └─ VP2 → DSI

OLDI Transmitters:            DSI Controller:
├─ OLDI0 (ID: 243)            ├─ DSI0 (ID: 231)
└─ OLDI1 (ID: 244)            └─ DPHY_TX0 (ID: 238)
```

#### Evolution of Implementation

##### Phase 1: Base DTS Cleanup

Removed hardcoded framebuffer from `k3-am62p5-sk.dts`:

```diff
 &{/chosen} {
     #address-cells = <2>;
     #size-cells = <2>;
     ranges;
-
-    framebuffer0: framebuffer@0 {
-        compatible = "simple-framebuffer";
-        power-domains = <&k3_pds 186 TI_SCI_PD_EXCLUSIVE>;
-        clocks = <&k3_clks 186 6>;
-        display = <&dss0>;
-        status = "disabled";
-        bootph-all;
-    };
 };
```

**Rationale**: Allows display-specific overlays to provide complete configuration without conflicts.

##### Phase 2: Initial Overlay Creation

Created initial DSI and HDMI-OLDI overlays with display-specific power domains and clocks.

**DSI Overlay**:
```dts
framebuffer0: framebuffer@0 {
    compatible = "simple-framebuffer";
    power-domains = <&k3_pds 232 TI_SCI_PD_EXCLUSIVE>,  /* DSS1 */
                    <&k3_pds 231 TI_SCI_PD_EXCLUSIVE>,  /* DSI0 */
                    <&k3_pds 238 TI_SCI_PD_EXCLUSIVE>;  /* DPHY_TX0 */
    clocks = <&k3_clks 232 8>,       /* DSS1 fck */
             <&k3_clks 232 7>,       /* DSS1 vp1 (incorrect) */
             <&k3_clks 232 4>;       /* DSS1 vp2 (correct) */
    display = <&dss1>;
    status = "disabled";
    bootph-all;
};
```

**HDMI-OLDI Combined Overlay**:
```dts
framebuffer0: framebuffer@0 {
    compatible = "simple-framebuffer";
    power-domains = <&k3_pds 186 TI_SCI_PD_EXCLUSIVE>;  /* DSS0 */
    clocks = <&k3_clks 186 6>,       /* DSS0 fck */
             <&k3_clks 186 5>,       /* DSS0 vp1 */
             <&k3_clks 186 2>;       /* DSS0 vp2 */
    display = <&dss0>;
    status = "disabled";
    bootph-all;
};
```

##### Phase 3: HDMI/OLDI Split

Split combined HDMI-OLDI overlay into separate variants for independent configuration.

**Rationale**: 
- HDMI and OLDI have different power domain requirements
- HDMI uses VP2, OLDI uses VP1
- Users should not need to include clocks/power-domains for unused display types

**HDMI Overlay**:
```dts
framebuffer0: framebuffer@0 {
    compatible = "simple-framebuffer";
    power-domains = <&k3_pds 186 TI_SCI_PD_EXCLUSIVE>;  /* DSS0 */
    clocks = <&k3_clks 186 6>,       /* DSS0 fck */
             <&k3_clks 186 2>;       /* DSS0 vp2 (DPI/HDMI) */
    display = <&dss0>;
    status = "disabled";
    bootph-all;
};
```

**OLDI Overlay**:
```dts
framebuffer0: framebuffer@0 {
    compatible = "simple-framebuffer";
    power-domains = <&k3_pds 186 TI_SCI_PD_EXCLUSIVE>,  /* DSS0 */
                    <&k3_pds 243 TI_SCI_PD_EXCLUSIVE>,  /* OLDI0 */
                    <&k3_pds 244 TI_SCI_PD_EXCLUSIVE>;  /* OLDI1 */
    clocks = <&k3_clks 186 6>,       /* DSS0 fck */
             <&dss0_vp1_clk>;        /* DSS0 vp1 (OLDI) */
    display = <&dss0>;
    status = "disabled";
    bootph-all;
};
```

##### Phase 4: DSI Clock Fix

Removed incorrect VP1 clock from DSI overlay.

```diff
 framebuffer0: framebuffer@0 {
     compatible = "simple-framebuffer";
     power-domains = <&k3_pds 232 TI_SCI_PD_EXCLUSIVE>,
                     <&k3_pds 231 TI_SCI_PD_EXCLUSIVE>,
                     <&k3_pds 238 TI_SCI_PD_EXCLUSIVE>;
     clocks = <&k3_clks 232 8>,       /* DSS1 fck */
-             <&k3_clks 232 7>,       /* DSS1 vp1 - INCORRECT */
              <&k3_clks 232 4>;       /* DSS1 vp2 - CORRECT */
     display = <&dss1>;
     status = "disabled";
     bootph-all;
 };
```

**Rationale**: DSI connects to `dss1_ports port@1`, which corresponds to VP2, not VP1.

## TIDSS Driver Fixes

### Multi-DSS Detection Issue

**Problem**: Both DSS0 and DSS1 would detect simplefb, with wrong DSS removing framebuffer.

**Solution**: Check simplefb `display` property to determine which DSS instance bootloader configured.

**Implementation** (simplified):
```c
static bool tidss_check_simplefb_device(struct tidss_device *tidss)
{
    struct device_node *simplefb_node;
    struct device_node *display_node;
    
    simplefb_node = of_find_node_by_name(NULL, "framebuffer");
    if (!simplefb_node)
        return false;
    
    display_node = of_parse_phandle(simplefb_node, "display", 0);
    if (!display_node)
        return false;
    
    /* Check if display points to our DSS instance */
    if (display_node != tidss->dev->of_node) {
        of_node_put(display_node);
        return false;
    }
    
    of_node_put(display_node);
    return true;
}
```

### Probe Order Fix

**Problem**: `check_for_simplefb_device()` called after `dispc_init()`, causing hardware reset before simplefb detection.

**Solution**: Move simplefb detection before hardware initialization.

**Implementation**:
```c
static int tidss_probe(struct platform_device *pdev)
{
    struct tidss_device *tidss;
    
    /* ... allocation and setup ... */
    
    /* Check for simplefb BEFORE initializing hardware */
    tidss->simplefb_enabled = tidss_check_simplefb_device(tidss);
    
    /* Now initialize hardware */
    ret = dispc_init(tidss);
    if (ret)
        return ret;
    
    /* ... rest of probe ... */
}
```

### WARN_ON Replacement

**Problem**: Aggressive `WARN_ON()` in `dispc_splash_fini()` triggered false warnings when `boot_enabled_vp_mask` was 0.

**Valid Scenarios for boot_enabled_vp_mask = 0**:
1. No bootloader splash screen (DSS was idle)
2. Multi-DSS systems where this DSS instance doesn't have the splash

**Solution**: Replace `WARN_ON()` with `dev_warn()` for informational logging.

```c
static void dispc_splash_fini(struct dispc_device *dispc)
{
    if (dispc->boot_enabled_vp_mask == 0) {
        dev_warn(dispc->dev, "No video ports enabled at boot\n");
        return;
    }
    
    /* ... cleanup boot-enabled video ports ... */
}
```

## Testing and Validation

### Test Scenarios

1. **AM62L3-EVM DSI**: 
   - U-Boot initializes DSI display with splash
   - Linux loads DSI simplefb overlay
   - TIDSS detects simplefb on correct DSS
   - Display remains active through boot

2. **AM62L3-EVM HDMI**:
   - U-Boot initializes HDMI display with splash
   - Linux loads HDMI simplefb overlay
   - Display handoff without flicker

3. **AM62P5-SK DSI**:
   - U-Boot initializes DSI on DSS1
   - DSS0 probes, doesn't detect simplefb (display != dss0)
   - DSS1 probes, detects simplefb (display == dss1)
   - Correct power domains preserved

4. **AM62P5-SK HDMI**:
   - U-Boot initializes HDMI on DSS0
   - DSS0 detects simplefb
   - DSS1 doesn't interfere

5. **AM62P5-SK OLDI**:
   - U-Boot initializes OLDI on DSS0
   - OLDI power domains preserved
   - Correct VP1 clock maintained

### Validation Criteria

- ✓ No display flicker during boot
- ✓ No kernel warnings in `dmesg`
- ✓ Correct DSS instance detects simplefb
- ✓ Power domains remain active during handoff
- ✓ Display pipeline initialized correctly by TIDSS

## Performance Considerations

### Boot Time Impact

Simplefb has minimal boot time impact:
- **Positive**: Display initialized once in U-Boot, reused by kernel
- **Negative**: Negligible DT parsing overhead for overlay

### Memory Impact

- Framebuffer memory allocated by U-Boot, reused by kernel
- No additional memory allocation required
- Typical framebuffer size: 1920x1200x4 = ~9MB

### Power Impact

- Power domains remain active during handoff (slight increase in power during boot)
- Once TIDSS takes over, normal power management applies
- Overall impact: negligible (boot phase is seconds)

## Future Enhancements

### Potential Improvements

1. **Dynamic Resolution Detection**: Allow U-Boot to communicate framebuffer parameters via reserved memory
2. **Multi-Display Support**: Support multiple simultaneous displays with multiple simplefb nodes
3. **Format Negotiation**: Better handling of pixel format mismatches between U-Boot and Linux
4. **Power Optimization**: More aggressive power domain management after handoff

### Upstream Submission

Considerations for upstreaming:
- Generalize power domain IDs (use symbolic names)
- Document binding updates for `display` property
- Submit TIDSS driver fixes separately
- Coordinate with U-Boot splash screen work

## Lessons Learned

### Design Insights

1. **Multi-Instance Hardware Requires Explicit Identification**: The `display` property proved critical for multi-DSS systems
2. **Probe Order Matters**: Hardware initialization must happen after simplefb detection
3. **Clock Configuration is Hardware-Specific**: Port numbers directly map to video port clocks
4. **Separate Overlays Better Than Combined**: Users prefer explicit, single-purpose overlays

### Common Pitfalls

1. **Incorrect Clock References**: Always verify port@N to VPN mapping
2. **Missing Power Domains**: Display corruption occurs if domains are powered down prematurely
3. **Wrong DSS Instance**: Multi-DSS systems require careful overlay selection
4. **Module vs Built-in**: Display drivers must be built-in for splash handoff

## References

### Git Commits

-  AM62L3 DSI simplefb overlay
-  AM62L3 HDMI simplefb overlay
-  AM62P5 remove base framebuffer
-  AM62P5 DSI simplefb overlay
-  AM62P5 HDMI-OLDI simplefb overlay
-  AM62P5 split HDMI/OLDI overlays
-  AM62P5 fix DSI clocks
-  TIDSS multi-DSS detection fix
-  TIDSS WARN_ON replacement
-  TIDSS probe order fix

### Documentation

- Linux kernel: `Documentation/devicetree/bindings/display/simple-framebuffer.yaml`
- TI AM62x TRM: Display Subsystem (DSS) chapter
- Device Tree Specification: Overlay syntax

### Related Work

- U-Boot splash screen implementation
- DRM/KMS fbdev emulation
- Linux simplefb driver: `drivers/video/fbdev/simplefb.c`
- TIDSS driver: `drivers/gpu/drm/tidss/`

## Appendix: Power Domain and Clock IDs

### AM62L3 IDs

| Component | Power Domain ID | Clock ID | Description |
|-----------|----------------|----------|-------------|
| DSS | 39 | 162 (fck), 161 (vp1) | Display Subsystem |
| DSI0 | 38 | - | DSI Controller |
| DPHY_TX0 | 86 | - | DSI PHY Transmitter |

### AM62P5 IDs

| Component | Power Domain ID | Clock ID | Description |
|-----------|----------------|----------|-------------|
| DSS0 | 186 | 186:6 (fck), 186:5 (vp1), 186:2 (vp2) | Display Subsystem 0 |
| DSS1 | 232 | 232:8 (fck), 232:7 (vp1), 232:4 (vp2) | Display Subsystem 1 |
| DSI0 | 231 | - | DSI Controller |
| DPHY_TX0 | 238 | - | DSI PHY Transmitter |
| OLDI0 | 243 | - | OLDI Transmitter 0 |
| OLDI1 | 244 | - | OLDI Transmitter 1 |

---

**Document Version**: 1.0  
**Last Updated**: November 2026  
**Maintained By**: TI Display Software Team
