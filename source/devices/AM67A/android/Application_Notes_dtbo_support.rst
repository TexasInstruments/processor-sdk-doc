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

   => env set adtbo_idx 9
   => saveenv
   => reset

.. warning::

   Multiple DTBOs are **not supported**.

The following Device-Tree Overlays are supported:

.. list-table:: AM67A-EVM
   :header-rows: 1
   :widths: 5 40

   * - Index
     - Description
   * - 8
     - CSI2 Quad RPi Camera IMX219
   * - 9
     - CSI2 Quad TEVI-OV5640 Camera
   * - 10
     - RPi 7inch touchscreen DSI panel
   * - 11
     - FPDLink Fusion display
   * - 12
     - Microtips Technology 10.1" (1920x1200) panel on the display interface (OLDI)
   * - 14
     - Enable pulse-width modulation (PWM) output on the user expansion header
