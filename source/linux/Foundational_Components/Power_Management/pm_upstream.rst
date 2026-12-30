.. _pm_upstream:

###############
Upstream Status
###############

At TI, developers practice an upstream-first mindset where all patches in the
SDK should be available in the upstream repositories as soon as possible.
However, because of the extensive community review process, getting patches
into the upstream repositories can take a long time, so features might appear
in the SDK before upstream.

This page tracks the status of all low power features in upstream. We encourage
users to review any pending series listed.

We update this page with each SDK release, so it might fall out of date as the
upstream community accepts new patches.

.. note::

   Upstream support for a wakeup source does not guarantee device tree
   configuration. Refer to the
   :ref:`"Wakeup Sources" <pm_wakeup_sources>` section for more information
   about how to configure wakeup sources.

.. ifconfig:: CONFIG_part_variant in ('AM62X')

   .. list-table:: Feature Upstream Status
      :widths: auto
      :header-rows: 1

      * - Feature
        - Upstream
        - Notes
      * - DeepSleep
        - Yes
        - Remoteproc graceful shutdown is not upstream. See additional steps below.
      * - MCU Only
        - Yes
        - Same remoteproc limitation as DeepSleep.
      * - Partial I/O
        - Yes
        -
      * - Dynamic Frequency Scaling
        - Yes
        -
      * - Standby
        - No
        -
      * - Runtime PM
        - Yes
        -

   .. list-table:: Wakeup Source Upstream Status
      :widths: auto
      :header-rows: 1

      * - Wakeup Source
        - DeepSleep
        - MCU Only
        - Partial I/O
        - Notes
      * - Real-Time Clock (RTC)
        - Yes
        - Yes
        -
        -
      * - MCU (WKUP) GPIO
        - Yes
        - Yes
        -
        -
      * - Main I/O Daisy Chain
        - Partial
        - Partial
        -
        - Upstream includes Main UART wakeup but not Main GPIO wakeup.
      * - USB
        - Yes
        - Yes
        -
        -
      * - WKUP UART
        - Yes
        - Yes
        -
        -
      * - MCU IPC
        -
        - Yes
        -
        -
      * - CAN I/O Daisy Chain
        - No
        - No
        - Yes
        -

.. ifconfig:: CONFIG_part_variant in ('AM62AX', 'AM62DX', 'AM62PX')

   .. list-table:: Feature Upstream Status
      :widths: auto
      :header-rows: 1

      * - Feature
        - Upstream
        - Notes
      * - DeepSleep
        - Yes
        -
      * - MCU Only
        - Yes
        -
      * - Partial I/O
        - Yes
        -
      * - I/O Only Plus DDR
        - Yes
        -
      * - Dynamic Frequency Scaling
        - Yes
        -
      * - Standby
        - No
        -
      * - Runtime PM
        - Yes
        -

   .. list-table:: Wakeup Source Upstream Status
      :widths: auto
      :header-rows: 1

      * - Wakeup Source
        - DeepSleep
        - MCU Only
        - Partial I/O
        - I/O Only Plus DDR
        - Notes
      * - Real-Time Clock (RTC)
        - Yes
        - Yes
        -
        -
        -
      * - WKUP GPIO
        - Yes
        - Yes
        -
        -
        -
      * - Main I/O Daisy Chain
        - Partial
        - Partial
        -
        -
        - Upstream includes Main UART wakeup but not Main GPIO wakeup.
      * - USB
        - Yes
        - Yes
        -
        -
        -
      * - WKUP UART
        - Yes
        - Yes
        -
        -
        -
      * - MCU IPC
        -
        - Yes
        -
        -
        -
      * - CAN I/O Daisy Chain
        - No
        - No
        - Yes
        - Yes
        -

.. ifconfig:: CONFIG_part_variant in ('AM62LX')

   .. important::

      TI has not yet upstreamed all low power mode features in Arm Trusted
      Firmware. The following list applies to upstream Linux only when using
      the TI fork for TF-A. Refer to
      :ref:`Arm Trusted Firmware <foundational-components-atf>` section for how
      to use the TI TF-A fork.

   .. list-table:: Feature Upstream Status
      :widths: auto
      :header-rows: 1

      * - Feature
        - Upstream
        - Notes
      * - DeepSleep
        - Yes
        -
      * - RTC + I/O + DDR
        - In progress
        - Linux patches pending review.
      * - RTC Only
        - In progress
        -
      * - Standby
        - In progress
        - Linux patches pending review.
      * - Dynamic Frequency Scaling
        - Yes
        -
      * - Runtime PM
        - Yes
        -
      * - Wakeup source detection
        - No
        -

   .. list-table:: Wakeup Source Upstream Status
      :widths: auto
      :header-rows: 1

      * - Wakeup Source
        - DeepSleep
        - RTC + I/O + DDR
        - RTC Only
        - Notes
      * - Real-Time Clock (RTC)
        - No
        - No
        - No
        -
      * - WKUP GPIO
        - Yes
        -
        -
        -
      * - Main I/O Daisy Chain
        - Partial
        -
        -
        - Upstream includes Main UART wakeup but not Main GPIO wakeup.
      * - WKUP I/O Daisy Chain
        - Yes
        - Yes
        -
        -
      * - WKUP UART
        - Yes
        -
        -
        -
      * - USB
        - Yes
        -
        -
        -
      * - RTC I/O
        - No
        - No
        - No
        -

***********************
Pending Upstream Series
***********************

.. ifconfig:: CONFIG_part_variant in ('AM62AX', 'AM62DX', 'AM62PX', 'AM62X')

   .. list-table:: Pending Upstream Series
      :widths: auto
      :header-rows: 1

      * - Series
        - Feature Covered
        - Codebase
      * - `can: m_can: introduce ti,am62-mcan compatible for out-of-band wakeup <https://lore.kernel.org/all/20261117-temp-v9-0-1d094ff918c6@ti.com/>`__
        - CAN I/O wakeup for DeepSleep
        - `Linux <https://github.com/torvalds/linux>`__
      * - `arm64: dts: ti: use ti,am62-mcan compatible for m_can devices <https://lore.kernel.org/all/20260912-smth-v3-0-6fa661ae5a4c@ti.com/>`__
        - CAN I/O wakeup for DeepSleep
        - `Linux <https://github.com/torvalds/linux>`__
      * - `Input: gpio-keys - support wakeup pinctrl state <https://lore.kernel.org/all/20261117-upstream-gpio-wakeup-v5-0-0e10aa2f7c1e@ti.com/>`__
        - Main GPIO wakeup
        - `Linux <https://github.com/torvalds/linux>`__
      * - `arm64: dts: ti: k3-am62l3-evm: add wakeup-source for GPIO button <https://lore.kernel.org/all/20260912-upstream-gpio-wakeup-dts-v1-1-2057d76c63aa@ti.com/>`__
        - Main GPIO wakeup
        - `Linux <https://github.com/torvalds/linux>`__

.. ifconfig:: CONFIG_part_variant in ('AM62LX')

   .. list-table:: Pending Upstream Series
      :widths: auto
      :header-rows: 1

      * - Series
        - Feature Covered
        - Codebase
      * - `cpuidle: psci: Assign domain callbacks to all CPU idle states <https://lore.kernel.org/all/20260831-topic-lpm-psci-domain-callbacks-v1-1-4a47d95c9c79@baylibre.com/>`__
        - RTC + I/O + DDR, standby
        - `Linux <https://github.com/torvalds/linux>`__
      * - `Input: gpio-keys - support wakeup pinctrl state <https://lore.kernel.org/all/20261117-upstream-gpio-wakeup-v5-0-0e10aa2f7c1e@ti.com/>`__
        - Main GPIO wakeup
        - `Linux <https://github.com/torvalds/linux>`__
      * - `arm64: dts: ti: k3-am62l3-evm: add wakeup-source for GPIO button <https://lore.kernel.org/all/20260912-upstream-gpio-wakeup-dts-v1-1-2057d76c63aa@ti.com/>`__
        - Main GPIO wakeup
        - `Linux <https://github.com/torvalds/linux>`__

   This is not the complete list of patches needed to enable RTC + I/O + DDR
   and standby. Additional series will be sent in the future.

***********
Workarounds
***********

.. ifconfig:: CONFIG_part_variant in ('AM62X')

   Remoteproc suspend/resume and graceful shutdown are not present upstream,
   which prevents Linux from suspend/resume to low power states. To enable
   suspend/resume on Linux remove the M4 remoteproc module by entering the
   following command into the Linux console of the EVM:

   .. code-block:: console

      root@am62xx-evm:~# rmmod ti_k3_m4_remoteproc

.. ifconfig:: CONFIG_part_variant in ('AM62AX', 'AM62DX', 'AM62PX', 'AM62LX')

   No workarounds are needed for |__PART_FAMILY_DEVICE_NAMES__|.
