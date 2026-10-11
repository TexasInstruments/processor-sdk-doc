###########################
Android Dual Screen Support
###########################

This application note contains steps to enable dual screen with Android in mirror mode or extended mode.

The following panel is currently supported with the |__PART_FAMILY_NAME__| SK EVM revision E3 board:

- **Microtips Technology USA (13-101HIEB0HF0-S) 10.1"  WUXGA (1920x1200) TFT LCD panel**

.. note::

   By default Android configures the displays in mirror mode: select **Mirror** in the
   **Connect to external display** dialog that Android shows when you connect the external (HDMI) display.

*******************************************************************
How to enable Microtips LVDS panel on |__PART_FAMILY_NAME__| SK EVM
*******************************************************************

**Steps to enable OLDI Panel DT overlay:**

#. Follow the :ref:`android-dtbo` guide.

*****************************************
How to enable Extended Display in Android
*****************************************

On Android 17, extended display requires desktop mode, which is off by default.

**Step to setup an android build environment:**

#. Follow the :ref:`android-download-aosp` download guide.

**Step to enable Extended Display:**

#. Edit :file:`device/ti/am62x/overlay/AndroidAM62Overlay/res/values/config.xml`:

   .. code-block:: xml

      <bool name="config_isDesktopModeSupported">true</bool>

#. Edit :file:`device.mk` file to add this:

   .. code-block:: makefile

      PRODUCT_COPY_FILES += \
         frameworks/native/data/etc/android.software.freeform_window_management.xml:$(TARGET_COPY_OUT_VENDOR)/etc/permissions/android.software.freeform_window_management.xml

#. Rebuild Android:
   Relaunch command from :ref:`android-build-aosp` build guide.

#. Follow :ref:`android-flashing` guide to flash Android images.

**Steps to use Extended Display:**

#. Boot with both displays plugged in and select **Desktop** in the **Connect to external display** dialog.
   If the dialog does not show, unplug and plug the HDMI cable again.

#. With a USB mouse, start apps on the external display from its taskbar.
