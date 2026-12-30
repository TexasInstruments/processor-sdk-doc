.. _android-sdcard-boot:

##################
Android on SD Card
##################

This application note contains steps to use SD Card instead of eMMC.


******************************
Build U-Boot with this changes
******************************

Download sources
================

Follow this link to download the :ref:`android-download-bootloaders`.

.. ifconfig:: CONFIG_part_variant in ('AM67A')

    AM67A uses its own fastboot configuration and Android environment. ``tiboot3`` must also
    become a GPT partition instead of a raw area in the eMMC ``boot0`` partition, which does
    not exist on an SD card.

Apply this patch in U-Boot source code:

.. ifconfig:: CONFIG_part_variant in ('AM62X', 'AM62PX')

    .. code-block:: diff

       diff --git a/configs/am62x_a53_android.config b/configs/am62x_a53_android.config
       index 55fa93b140f9..dd0d36069d74 100644
       --- a/configs/am62x_a53_android.config
       +++ b/configs/am62x_a53_android.config
       @@ -5,7 +5,7 @@ CONFIG_USB_FUNCTION_FASTBOOT=y
        CONFIG_FASTBOOT_BUF_ADDR=0xC0000000
        CONFIG_FASTBOOT_BUF_SIZE=0x2F000000
        CONFIG_FASTBOOT_FLASH=y
       -CONFIG_FASTBOOT_FLASH_MMC_DEV=0
       +CONFIG_FASTBOOT_FLASH_MMC_DEV=1
        CONFIG_CMD_GPT=y # Needed for FASTBOOT_CMD_OEM_FORMAT
        CONFIG_RANDOM_UUID=y # Needed for FASTBOOT_CMD_OEM_FORMAT
        CONFIG_FASTBOOT_CMD_OEM_FORMAT=y
       diff --git a/include/env/ti/android.env b/include/env/ti/android.env
       index a058beb7fc42..693806550853 100644
       --- a/include/env/ti/android.env
       +++ b/include/env/ti/android.env
       @@ -24,8 +24,8 @@ partitions+=name=userdata,size=-,uuid=${uuid_gpt_userdata}
        fastboot_raw_partition_bootenv=0x800 0x400 mmcpart 1
        fastboot.partition-type:metadata=f2fs

       -boot_targets=mmc0
       -mmcdev=0
       +boot_targets=mmc1
       +mmcdev=1
        bootmeths=android
        vendor_boot_comp_addr_r=0xd0000000
        bootcmd=bootflow scan -lb

.. ifconfig:: CONFIG_part_variant in ('AM67A')

    .. code-block:: diff

       diff --git a/board/ti/j722s/j722s.env b/board/ti/j722s/j722s.env
       index ec7e501b3b7d..c07f083ca013 100644
       --- a/board/ti/j722s/j722s.env
       +++ b/board/ti/j722s/j722s.env
       @@ -22,6 +22,7 @@ rproc_fw_binaries= 0 /lib/firmware/j722s-mcu-r5f0_0-fw 2 /lib/firmware/j722s-mai

        #if CONFIG_BOOTMETH_ANDROID
        partitions=name=bootloader,start=5M,size=8M,uuid=${uuid_gpt_bootloader};
       +partitions+=name=tiboot3,start=4M,size=1M,uuid=${uuid_gpt_tiboot3};
        partitions+=name=misc,start=13824K,size=512K,uuid=${uuid_gpt_misc};
        partitions+=name=frp,size=512K,uuid=${uuid_gpt_frp};
        partitions+=name=boot_a,size=40M,uuid=${uuid_gpt_boot_a};
       @@ -44,12 +45,11 @@ partitions+=name=persist,size=32M,uuid=${uuid_gpt_persist};
        partitions+=name=userdata,size=-,uuid=${uuid_gpt_userdata}

        fastboot_raw_partition_bootenv=0x800 0x400 mmcpart 1
       -fastboot_raw_partition_tiboot3=0x0 0x800 mmcpart 1

        fastboot.partition-type:metadata=f2fs

       -boot_targets=mmc0
       -mmcdev=0
       +boot_targets=mmc1
       +mmcdev=1
        bootmeths=android
        vendor_boot_comp_addr_r=0xd0000000
        init_boot_comp_addr_r=0xd2000000
       diff --git a/configs/j722s_a53_android.config b/configs/j722s_a53_android.config
       index e805626bd6c9..fc22d5b99cd2 100644
       --- a/configs/j722s_a53_android.config
       +++ b/configs/j722s_a53_android.config
       @@ -5,7 +5,7 @@ CONFIG_USB_FUNCTION_FASTBOOT=y
        CONFIG_FASTBOOT_BUF_ADDR=0xC0000000
        CONFIG_FASTBOOT_BUF_SIZE=0x2F000000
        CONFIG_FASTBOOT_FLASH=y
       -CONFIG_FASTBOOT_FLASH_MMC_DEV=0
       +CONFIG_FASTBOOT_FLASH_MMC_DEV=1
        CONFIG_CMD_GPT=y # Needed for FASTBOOT_CMD_OEM_FORMAT
        CONFIG_RANDOM_UUID=y # Needed for FASTBOOT_CMD_OEM_FORMAT
        CONFIG_FASTBOOT_CMD_OEM_FORMAT=y

Build U-Boot
============

Follow this link to build the :ref:`android-build-bootloaders`.

.. ifconfig:: CONFIG_part_variant in ('AM62X')

   Rebuild U-Boot then copy :file:`u-boot.img` in Android build system environment : :file:`vendor/ti/am62x/bootloader/am62-sk`

.. ifconfig:: CONFIG_part_variant in ('AM62PX')

   Rebuild U-Boot then copy :file:`u-boot.img` in Android build system environment : :file:`vendor/ti/am62x/bootloader/am62px-sk`

.. ifconfig:: CONFIG_part_variant in ('AM67A')

   Rebuild U-Boot then copy :file:`u-boot-<mode>.img` in Android build system environment : :file:`vendor/ti/am62x/bootloader/2026.01/am67a-evm`,
   where ``<mode>`` is the U-Boot build ``--mode``: ``debug`` for ``userdebug`` Android builds, ``release`` for ``user`` builds.

Build Android
=============

Follow this link to build :ref:`android-build-aosp`.
Go in your Android environment then rebuild with ``TARGET_SDCARD_BOOT=true`` build args:

.. code-block:: console

   $ cd ${YOUR_PATH}/ti-aosp-17
   $ source build/envsetup.sh
   $ lunch <BUILD_TARGET>
   $ m TARGET_SDCARD_BOOT=true


****************
Flashing SD Card
****************

.. warning::
    Minimal size for SD card is ``16GB``

- Change the boot mode DIP switches to SD card boot mode:

.. ifconfig:: CONFIG_part_variant in ('AM62X')

   .. list-table::
      :widths: 16 16 16
      :header-rows: 1

      * - Switch Label
        - SW2: 12345678
        - SW3: 12345678

      * - SD
        - 01000000
        - 11000010

.. ifconfig:: CONFIG_part_variant in ('AM62PX')

   .. list-table::
      :widths: 16 16 16
      :header-rows: 1

      * - Switch Label
        - SW5: 12345678
        - SW4: 12345678

      * - SD
        - 01000000
        - 11000010

.. ifconfig:: CONFIG_part_variant in ('AM67A')

   .. list-table::
      :widths: 16 16 16
      :header-rows: 1

      * - Switch Label
        - SW3: 12345678
        - SW4: 12345678

      * - SD
        - 11000010
        - 01000000

.. note::

   The boot mode switches are only read at power-on. After changing them, and whenever
   a ``reset`` does not restart the board, power cycle the board instead of resetting it.
   When booting from the SD card, the secondary program loader (SPL) log shows ``Trying to boot from MMC2``.

- Go in :file:`out` directory in android environment.

  .. ifconfig:: CONFIG_part_variant in ('AM62X', 'AM62PX')

     .. code-block:: console

        $ cd out/target/product/am62p
        $ sudo ./flashall.sh --board="am62px-sk" --sdcard="/dev/sdX"

  .. ifconfig:: CONFIG_part_variant in ('AM67A')

     .. code-block:: console

        $ cd out/target/product/am67a
        $ sudo ./flashall.sh --board="am67a-evm" --sdcard="/dev/sdX"

  .. note::

     To disable AVB, pass the ``--disable-avb`` argument to :file:`flashall.sh`:

     .. ifconfig:: CONFIG_part_variant in ('AM62X', 'AM62PX')

        .. code-block:: console

           $ sudo ./flashall.sh --board="am62px-sk" --sdcard="/dev/sdX" --disable-avb

     .. ifconfig:: CONFIG_part_variant in ('AM67A')

        .. code-block:: console

           $ sudo ./flashall.sh --board="am67a-evm" --sdcard="/dev/sdX" --disable-avb

:file:`flashall.sh` **script print in your console instruction to do**

.. tip::
    Replace X in ``/dev/sdX/`` by letter corresponding to your SD card
