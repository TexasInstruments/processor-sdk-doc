.. _android-dtbo:

###########################
Device Tree Overlay Support
###########################

This application note contains steps to configure Device Tree Overlays (DTBO).
DTBOs can be enabled from U-Boot when extra peripherals are connected to the board.

.. attention::

   DTBOs are **board specific**.

It's possible to change the ``adtbo_idx`` from the U-Boot shell.
For example:

.. code-block:: console

   => env set adtbo_idx 1
   => saveenv
   => reset

.. warning::

   Multiple DTBOs are **not supported**.

The following Device-Tree Overlays are supported:

.. list-table:: AM62Px-SK EVM
   :header-rows: 1
   :widths: 5 40

   * - Index
     - Description
   * - 0
     - HDMI audio output (bridge by shorting a (J24) header on the board.)
   * - 1
     - Digilent PCam 5C OV5640 Camera
   * - 2
     - TEVI-OV5640C-S84-IR-RPI Camera
   * - 3
     - Enable the Main and micro controller unit (MCU) domain general-purpose input/output (GPIO) and
       CANUART wakeup sources (disables the display subsystem: no High-Definition Multimedia
       Interface (HDMI) output)
   * - 4
     - 4x MCAN interfaces (requires external CAN transceivers)
   * - 5
     - Microtips Technology USA 10.1" WUXGA (1920x1200) OLDI panel
   * - 6
     - M.2-CC3351 WiFi board on the M.2 connector
   * - 7
     - RPi 7inch touchscreen DSI panel

.. note::

   With the modular controller area network (MCAN) overlay (``adtbo_idx`` 4), the kernel
   creates the ``can0`` to ``can3`` interfaces. Android does not load kernel modules on first
   use, so it does not load the controller area network (CAN) socket protocol modules at boot.
   Load them manually before using SocketCAN from userspace:

   .. code-block:: console

      $ adb root
      $ adb shell modprobe -d /system_dlkm/lib/modules can-raw
