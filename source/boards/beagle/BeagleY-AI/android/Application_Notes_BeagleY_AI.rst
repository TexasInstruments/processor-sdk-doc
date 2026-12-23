.. _beagley-ai-app-note:

###########################
BeagleY-AI Application Note
###########################

************
Introduction
************

BeagleY-AI is built around the TI J722S SoC (quad-core Arm® Cortex®-A53) with 4 GB of RAM.
It has no eMMC: Android boots and runs from the SD card.

Android on BeagleY-AI uses the AM67A images built for SD card boot, with the BeagleY-AI
bootloaders.

***********
Limitations
***********

Untested Features
=================

The following features have not been validated in this release:

* PCI Express (PCIe) interface
* Board identifier EEPROM
* LVDS display interface
* MIPI-DSI display interface
* DSP for AI acceleration
* Audio
* Bluetooth

************************
Building the bootloaders
************************

The BeagleY-AI bootloaders need a U-Boot patch and the BeagleY-AI board configuration
on top of the Android release.
See :ref:`android-download-bootloaders` to get the bootloader sources.

Download the patch :download:`BeagleY-AI_u-boot.patch </android/patches/BeagleY-AI_u-boot.patch>`
and put it in the :file:`${YOUR_PATH}/ti-bootloader-aosp/u-boot` folder, then apply and commit it
(:file:`release_android.sh` does not build with uncommitted changes):

.. code-block:: console

   $ cd ${YOUR_PATH}/ti-bootloader-aosp/u-boot
   $ git apply --index BeagleY-AI_u-boot.patch
   $ git commit -m "board: beagley-ai: add Android 17 support"

Enable the BeagleY-AI board configuration, and commit it as well:

.. code-block:: console

   $ cd ${YOUR_PATH}/ti-bootloader-aosp/build
   $ git mv config/boards/am67a-beagley-ai.yaml.disabled config/boards/am67a-beagley-ai.yaml
   $ git commit -m "config: enable am67a-beagley-ai"

Build the BeagleY-AI bootloaders and copy them into the Android tree:

.. code-block:: console

   $ cd ${YOUR_PATH}/ti-bootloader-aosp/
   $ ./build/release_android.sh --aosp=${YOUR_PATH}/ti-aosp-17 --config=build/config/boards/am67a-beagley-ai.yaml

******************
Building the image
******************

Build the AM67A image for SD card boot. ``TARGET_SDCARD_BOOT=true`` is required since BeagleY-AI
has no eMMC. See :ref:`android-build-aosp` for the build environment.

.. code-block:: console

   $ cd ${YOUR_PATH}/ti-aosp-17
   $ source build/envsetup.sh
   $ lunch am67a-cp2a-userdebug
   $ m TARGET_SDCARD_BOOT=true

**************************
Initial flashing procedure
**************************

Flashing Android requires the SD card.

#. Plug a 16 GB or larger SD card into your host computer.

#. Run the :file:`flashall.sh` script with the following arguments:

   .. code-block:: console

      $ cd ${YOUR_PATH}/ti-aosp-17/out/target/product/am67a
      # Replace X with your SD card device
      $ sudo ./flashall.sh --board=am67a-beagley-ai --sdcard=/dev/sdX

   The script first writes the bootloaders to the SD card, then waits:

   .. code-block:: console

      Insert SD card on board, Power ON and interrupt U-Boot to go in console to do this command:
       Interrupt U-boot  to go in console:
      => fastboot 0
      When it's Done
      Press any key to continue...

   Keep this terminal open.

#. Insert the SD card into the BeagleY-AI, connect its USB-C port to the host computer and open
   its serial console (115200 baud), for example:

   .. code-block:: console

      $ sudo picocom -b 115200 /dev/ttyACM0

#. Power on the board and press :kbd:`Space` when U-Boot prompts:

   .. code-block:: console

      U-Boot 2026.01

      SoC:   J722S SR1.0 HS-FS
      Model: BeagleBoard.org BeagleY-AI
      DRAM:  2 GiB (total 4 GiB)
      Core:  98 devices, 34 uclasses, devicetree: separate
      MMC:   mmc@fa00000: 1
      Loading Environment from nowhere... OK
      In:    serial@2800000
      Out:   serial@2800000
      Err:   serial@2800000
      Net:   eth0: ethernet@8000000port@1
      Press SPACE to abort autoboot in 2 seconds

   Then start fastboot:

   .. code-block:: console

      => fastboot 0

#. In the :file:`flashall.sh` terminal, press any key. The script partitions the SD card through
   fastboot and flashes the Android images. It ends with:

   .. code-block:: console

      flashing done, you can issue the 'fastboot reboot' command

#. Reboot the board:

   .. code-block:: console

      $ fastboot reboot

   BeagleY-AI boots Android from the SD card.
