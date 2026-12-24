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

*******************
Downloading sources
*******************

BeagleY-AI needs the ``12.00.01`` manifests. Use them instead of the ``12.00.00`` manifests listed
in the other pages of this documentation, which do not include the BeagleY-AI support.

See :ref:`android-building` to set up the build environment, then create a folder for the sources:

.. code-block:: console

   $ mkdir ~/12_00_01 && cd $_
   $ export YOUR_PATH=$PWD

Fetch the Android sources:

.. code-block:: console

   $ mkdir ${YOUR_PATH}/ti-aosp-17 && cd $_
   $ repo init --depth=1 -u https://git.ti.com/git/android/manifest.git -b android17-release -m releases/RLS_12_00_01.xml
   $ repo sync

The Android sources contain pre-built kernel and bootloader binaries for BeagleY-AI.
To use them as-is, go directly to :ref:`beagley-ai-build-image`.

********************************
Rebuilding the kernel (optional)
********************************

Fetch the kernel sources:

.. code-block:: console

   $ mkdir ${YOUR_PATH}/ti-kernel-aosp/ && cd $_
   $ repo init --depth=1 -u https://git.ti.com/git/android/manifest.git -b android17-release -m releases/RLS_12_00_01_Kernel.xml
   $ repo sync

Build the kernel and copy it into the Android tree:

.. code-block:: console

   $ cd ${YOUR_PATH}/ti-kernel-aosp/
   $ export DIST_DIR=${YOUR_PATH}/ti-aosp-17/device/ti/am62x-kernel/kernel/6.18
   $ ./tools/bazel run --config=ti //private/devices/ti/am6x:ti_dist -- --destdir=$DIST_DIR

*************************************
Rebuilding the bootloaders (optional)
*************************************

Install the dependencies listed in the :ref:`Android Bootloaders <android-download-bootloaders>` page,
then fetch the bootloader sources:

.. code-block:: console

   $ mkdir ${YOUR_PATH}/ti-bootloader-aosp/ && cd $_
   $ repo init --depth=1 -u https://git.ti.com/git/android/manifest.git -b android17-release -m releases/RLS_12_00_01_Bootloader.xml
   $ repo sync

These sources need a U-Boot patch and the BeagleY-AI board configuration.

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

.. _beagley-ai-build-image:

******************
Building the image
******************

Build the AM67A image for SD card boot. ``TARGET_SDCARD_BOOT=true`` is required since BeagleY-AI
has no eMMC.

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
