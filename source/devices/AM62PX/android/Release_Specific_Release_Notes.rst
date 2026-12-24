.. _release-specific-release-notes:

#############
Release Notes
#############

************
Introduction
************

The Processor Software Development Kit for Android provides a fundamental software platform for development, deployment and execution of Android-based application and includes the following:

   * Bootloader components
   * Linux kernel and
   * Android file system


*********
Licensing
*********

Please refer to the software manifest, which outlines the licensing
status for all packages included in this release. The manifest can be
found on the SDK download page.

****************
Release 12.00.01
****************

Released on December 2026

What's new
==========

This release is based on Android 17:

* Android 17 and Android 17 Car
* Linux kernel 6.18.32
* U-Boot 2026.01

Changes since 12.00.00:

* Add the DP83867 Ethernet PHY driver to the kernel

Release Features
================

Following features are enabled/tested in this release for AM62Px Android:

* **Boot:** eMMC boot, fastboot based flashing, A/B partition
* **Security:** Keymint and gatekeeper implementation with OP-TEE, device lock/unlock support, custom AVB keys support
* **Platform:** SELinux enforced mode with user build, ADB over USB
* **Connectivity:** Ethernet, USB touch, basic USB NCM, CC33XX M.2 Module Wi-Fi support
* **Graphics:** GPU accelerated UI with drm_hwcomposer
* **Audio:** HDMI output and jack audio output/input
* **Multimedia:** :ref:`HW video decode (h264, hevc) encode (h264) <Android Multimedia Wave5>`, USB camera, :ref:`CSI camera <android-csi-camera>`
* **Android Baseport:** Support of Generic System Image
* **Display:** Support for LVDS panel and dual display (mirroring and extended)
* **Display:** Support for the RPI 7Inch touchscreen DSI panel.

.. _release-specific-build-information:

SDK Components and Versions
===========================

+------------------------------------+-------------------------------------------------------------------------------+
| **Component**                      |  **Version**                                                                  |
+====================================+===============================================================================+
| **Android**                        | Android 17 / Android 17 Car                                                   |
+------------------------------------+-------------------------------------------------------------------------------+
| **Linux kernel**                   | Linux 6.18.32                                                                 |
+------------------------------------+-------------------------------------------------------------------------------+
| **Linux kernel toolchain**         | clang-r584948c                                                                |
+------------------------------------+-------------------------------------------------------------------------------+
| **U-boot**                         | 2026.01                                                                       |
+------------------------------------+-------------------------------------------------------------------------------+
| **GCC Toolchain**                  | GNU Toolchain for the A-profile Architecture 13.3 (rel1)                      |
+------------------------------------+-------------------------------------------------------------------------------+
| **Base Linux SDK**                 | Processor SDK Linux AM62Px 12.02.00.07                                        |
+------------------------------------+-------------------------------------------------------------------------------+
| **Hardware Supported**             | AM62PX-SK                                                                     |
+------------------------------------+-------------------------------------------------------------------------------+

*************
Documentation
*************

- :ref:`android-prebuilts` page provides information on getting started with pre-built binaries and booting the Android images on EVM.
- :ref:`android-building` page provides information on downloading and building the Android images from sources.
- :ref:`android-application-notes` page provides Application Notes.

************
Host Support
************

The Processor SDK is developed, built and verified on Ubuntu 20.04 and 22.04. For all other
versions of host support refer to Android documentation.


************
Known Issues
************

.. list-table::
   :header-rows: 1
   :widths: 10 40 40 10

   * - Issues
     - Description
     - Post Release Fix
     - Component

   * - **SITSW-4268**
     - Android: Seek operation not functional during playback
     - N/A
     - N/A

   * - **SITSW-6901**
     - Android: In middle of video playback relaunching another video results in crash
     - N/A
     - N/A

   * - **N/A**
     - Android Car: the screen can stay on "Android is starting" after boot. To recover, run:

       ``adb shell am start -W --user 10 -a android.intent.action.MAIN -c android.intent.category.HOME -f 0x10008000``
     - Potential fix: Android Open Source Project (AOSP) ``android-17.0.0_r2`` change
       `Finish user switch immediately if user's top running activity is idle
       <https://android.googlesource.com/platform/frameworks/base/+/a5758e315f54191ba7923bd83abb6b04532bfaa2>`__
       in ``frameworks/base``
     - Android framework
