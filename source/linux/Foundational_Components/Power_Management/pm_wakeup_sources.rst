.. _pm_wakeup_sources:

##############
Wakeup Sources
##############

This section talks about the multiple ways in which we can wakeup the |__PART_FAMILY_DEVICE_NAMES__| SoC from various low power modes.
The |__PART_FAMILY_DEVICE_NAMES__| SoC support various wakeup sources like GP Timers, RTC Timer, UART, I2C, WKUP GPIO, and I/O Daisy Chain.

The table below lists the wakeup sources supported in this SDK release and whether that source is
valid for given low power modes:

.. ifconfig:: CONFIG_part_variant in ('AM62X')

   +------------------------------------------------+-----------+----------+-------------+
   |  Wakeup Source                                 | DeepSleep | MCU Only | Partial I/O |
   +================================================+===========+==========+=============+
   | Real-Time Clock (RTC)                          | Yes       | Yes      | No          |
   +------------------------------------------------+-----------+----------+-------------+
   | MCU (WKUP) GPIO                                | Yes       | Yes      | No          |
   +------------------------------------------------+-----------+----------+-------------+
   | Main I/O Daisy Chain (Main GPIO and Main UART) | Yes       | Yes      | No          |
   +------------------------------------------------+-----------+----------+-------------+
   | USB Wakeup                                     | Yes       | Yes      | No          |
   +------------------------------------------------+-----------+----------+-------------+
   | WKUP UART                                      | Yes       | Yes      | No          |
   +------------------------------------------------+-----------+----------+-------------+
   | MCU IPC (for MCU Only mode)                    | No        | Yes      | No          |
   +------------------------------------------------+-----------+----------+-------------+
   | CAN I/O Daisy Chain                            | Yes       | Yes      | Yes         |
   +------------------------------------------------+-----------+----------+-------------+

.. ifconfig:: CONFIG_part_variant in ('AM62AX', 'AM62PX', 'AM62DX')

   +------------------------------------------------+-----------+------+---------+----------+
   |  Wakeup Source                                 | DeepSleep | MCU  | Partial | I/O Only |
   |                                                |           | Only | I/O     | Plus DDR |
   +================================================+===========+======+=========+==========+
   | Real-Time Clock (RTC)                          | Yes       | Yes  | No      | No       |
   +------------------------------------------------+-----------+------+---------+----------+
   | MCU (WKUP) GPIO                                | Yes       | Yes  | No      | No       |
   +------------------------------------------------+-----------+------+---------+----------+
   | Main I/O Daisy Chain (Main GPIO and Main UART) | Yes       | Yes  | No      | No       |
   +------------------------------------------------+-----------+------+---------+----------+
   | USB Wakeup                                     | Yes       | Yes  | No      | No       |
   +------------------------------------------------+-----------+------+---------+----------+
   | WKUP UART                                      | Yes       | Yes  | No      | No       |
   +------------------------------------------------+-----------+------+---------+----------+
   | MCU IPC (for MCU Only mode)                    | No        | Yes  | No      | No       |
   +------------------------------------------------+-----------+------+---------+----------+
   | CAN I/O Daisy Chain                            | Yes       | Yes  | Yes     | Yes      |
   +------------------------------------------------+-----------+------+---------+----------+

.. ifconfig:: CONFIG_part_variant in ('AM62LX')

   +------------------------------------------------+---------------------+------------+-----------------+----------+
   |  Wakeup Source                                 | DSS plus DeepSleep  | DeepSleep  | RTC + I/O + DDR | RTC Only |
   +================================================+=====================+============+=================+==========+
   | Real-Time Clock (RTC)                          | Yes                 | Yes        | Yes             | Yes      |
   +------------------------------------------------+---------------------+------------+-----------------+----------+
   | WKUP GPIO                                      | Yes                 | Yes        | No              | No       |
   +------------------------------------------------+---------------------+------------+-----------------+----------+
   | Main I/O Daisy Chain (Main GPIO and Main UART) | Yes                 | Yes        | No              | No       |
   +------------------------------------------------+---------------------+------------+-----------------+----------+
   | WKUP I/O Daisy Chain                           | Yes                 | Yes        | Yes             | No       |
   +------------------------------------------------+---------------------+------------+-----------------+----------+
   | WKUP UART                                      | No                  | Yes        | No              | No       |
   +------------------------------------------------+---------------------+------------+-----------------+----------+
   | USB Wakeup                                     | Yes                 | Yes        | No              | No       |
   +------------------------------------------------+---------------------+------------+-----------------+----------+
   | RTC I/O                                        | Yes                 | Yes        | Yes             | Yes      |
   +------------------------------------------------+---------------------+------------+-----------------+----------+

*********************
Real-Time Clock (RTC)
*********************

It's possible to use the SoC's internal RTC to wakeup the system using the command rtcwake:

.. code-block:: console

   rtcwake

   - Show whether an alarm is set or not:
      rtcwake -m show -v

   - Suspend to RAM and wakeup after 10 seconds:
      rtcwake -m mem -s {{10}}

   - Disable a previously set alarm:
      rtcwake -m disable

   - Perform a dry run to wakeup the computer at a given time. (Press Ctrl + C to abort):
      rtcwake -m on --date {{hh:ss}}

For example, to wakeup from DeepSleep in 10 seconds, use the command like this:

.. ifconfig:: CONFIG_part_variant in ('AM62X')

   .. note::

      An additional :code:`-d rtc1` option is required on BeaglePlay as the SoC's
      internal RTC gets probed as rtc1

   .. code-block:: console

      root@am62xx-evm:~# rtcwake -s 10 -m mem
      rtcwake: wakeup from "mem" using /dev/rtc0 at Thu Jan 1 00:00:45 1970
      [ 28.038332] PM: suspend entry (deep)
      [ 28.042057] Filesystems sync: 0.000 seconds
      [ 28.050312] Freezing user space processes
      [ 28.052137] Freezing user space processes completed (elapsed 0.001 seconds)
      [ 28.052162] OOM killer disabled.
      [ 28.052166] Freezing remaining freezable tasks
      [ 28.053557] Freezing remaining freezable tasks completed (elapsed 0.001 seconds)
      [ 28.053571] printk: Suspending console(s) (use no_console_suspend to debug)
      [ 28.138190] ti-sci 44043000.system-controller: ti_sci_cmd_set_device_constraint: device: 179: state: 1: ret 0
      [ 28.148680] ti-sci 44043000.system-controller: ti_sci_cmd_set_device_constraint: device: 178: state: 1: ret 0
      [ 29.911265] omap8250 2800000.serial: PM domain pd:146 will not be powered off
      [ 29.923288] ti-sci 44043000.system-controller: ti_sci_cmd_set_device_constraint: device: 117: state: 1: ret 0
      [ 30.789584] remoteproc remoteproc0: stopped remote processor 5000000.m4fss
      [ 30.981215] Disabling non-boot CPUs ...
      [ 30.983394] psci: CPU1 killed (polled 0 ms)
      [ 30.986714] psci: CPU2 killed (polled 0 ms)
      [ 30.990028] psci: CPU3 killed (polled 0 ms)
      [ 30.991437] Enabling non-boot CPUs ...
      [ 31.011850] Detected VIPT I-cache on CPU1
      [ 31.011909] GICv3: CPU1: found redistributor 1 region 0:0x00000000018a0000
      [ 31.011972] CPU1: Booted secondary processor 0x0000000001 [0x410fd034]
      [ 31.013028] CPU1 is up
      [ 31.033291] Detected VIPT I-cache on CPU2
      [ 31.033322] GICv3: CPU2: found redistributor 2 region 0:0x00000000018c0000
      [ 31.033365] CPU2: Booted secondary processor 0x0000000002 [0x410fd034]
      [ 31.034221] CPU2 is up
      [ 31.054487] Detected VIPT I-cache on CPU3
      [ 31.054524] GICv3: CPU3: found redistributor 3 region 0:0x00000000018e0000
      [ 31.054573] CPU3: Booted secondary processor 0x0000000003 [0x410fd034]
      [ 31.055431] CPU3 is up
      [ 31.058242] ti-sci 44043000.system-controller: ti_sci_resume: wakeup source: 0x50
      [ 33.771971] am65-cpsw-nuss 8000000.ethernet: set new flow-id-base 19
      [ 34.177716] am65-cpsw-nuss 8000000.ethernet eth0: PHY [8000f00.mdio:00] driver [TI DP83867] (irq=POLL)
      [ 34.177741] am65-cpsw-nuss 8000000.ethernet eth0: configuring for phy/rgmii-rxid link mode
      [ 34.184415] am65-cpsw-nuss 8000000.ethernet eth1: PHY [8000f00.mdio:01] driver [TI DP83867] (irq=POLL)
      [ 34.184425] am65-cpsw-nuss 8000000.ethernet eth1: configuring for phy/rgmii-rxid link mode
      [ 34.400791] OOM killer enabled.
      [ 34.403934] Restarting tasks ... done.
      [ 34.408982] random: crng reseeded on system resumption
      [ 34.555214] k3-m4-rproc 5000000.m4fss: Core is off in resume
      [ 34.560924] remoteproc remoteproc0: powering up 5000000.m4fss
      [ 34.566695] remoteproc remoteproc0: Booting fw image am62-mcu-m4f0_0-fw, size 55016
      [ 34.595350] rproc-virtio rproc-virtio.2.auto: assigned reserved memory node m4f-dma-memory@9cb00000
      [ 34.605831] virtio_rpmsg_bus virtio1: rpmsg host is online
      [ 34.611540] rproc-virtio rproc-virtio.2.auto: registered virtio1 (type 7)
      [ 34.618396] remoteproc remoteproc0: remote processor 5000000.m4fss is now up
      [ 34.619659] virtio_rpmsg_bus virtio1: creating channel ti.ipc4.ping-pong addr 0xd
      [ 34.633257] virtio_rpmsg_bus virtio1: creating channel rpmsg_chrdev addr 0xe
      [ 34.645777] PM: suspend exit
      root@am62xx-evm:~#

.. ifconfig:: CONFIG_part_variant in ('AM62AX', 'AM62DX')

   .. code-block:: console

      root@am62axx-evm:~# rtcwake -s 10 -m mem
      rtcwake: wakeup from "mem" using rtc1 at Thu Jan  1 00:01:31 1970
      [   68.915144] PM: suspend entry (deep)
      [   68.918851] Filesystems sync: 0.000 seconds
      [   68.926581] Freezing user space processes
      [   68.932192] Freezing user space processes completed (elapsed 0.001 seconds)
      [   68.939174] OOM killer disabled.
      [   68.942402] Freezing remaining freezable tasks
      [   68.948218] Freezing remaining freezable tasks completed (elapsed 0.001 seconds)
      [   68.955615] printk: Suspending console(s) (use no_console_suspend to debug)
      [   68.967023] ti-sci 44043000.system-controller: ti_sci_cmd_set_device_constraint: device: 179: state: 1: ret 0
      [   68.967177] ti-sci 44043000.system-controller: ti_sci_cmd_set_device_constraint: device: 178: state: 1: ret 0
      [   68.975296] ti-sci 44043000.system-controller: ti_sci_cmd_set_device_constraint: device: 117: state: 1: ret 0
      [   68.982165] remoteproc remoteproc0: stopped remote processor 7e000000.dsp
      [   68.007805] remoteproc remoteproc1: stopped remote processor 79000000.r5f
      [   68.010972] Disabling non-boot CPUs ...
      [   68.013268] psci: CPU1 killed (polled 0 ms)
      [   68.016262] psci: CPU2 killed (polled 4 ms)
      [   68.019303] psci: CPU3 killed (polled 4 ms)
      [   68.020139] Enabling non-boot CPUs ...
      [   68.020472] Detected VIPT I-cache on CPU1
      [   68.020515] GICv3: CPU1: found redistributor 1 region 0:0x00000000018a0000
      [   68.020568] CPU1: Booted secondary processor 0x0000000001 [0x410fd034]
      [   68.021670] CPU1 is up
      [   68.021915] Detected VIPT I-cache on CPU2
      [   68.021943] GICv3: CPU2: found redistributor 2 region 0:0x00000000018c0000
      [   68.021982] CPU2: Booted secondary processor 0x0000000002 [0x410fd034]
      [   68.022911] CPU2 is up
      [   68.023158] Detected VIPT I-cache on CPU3
      [   68.023188] GICv3: CPU3: found redistributor 3 region 0:0x00000000018e0000
      [   68.023233] CPU3: Booted secondary processor 0x0000000003 [0x410fd034]
      [   68.024279] CPU3 is up
      [   68.024692] ti-sci 44043000.system-controller: ti_sci_resume: wakeup source: 0x50
      [   68.037668] am65-cpsw-nuss 8000000.ethernet: set new flow-id-base 19
      [   68.053755] am65-cpsw-nuss 8000000.ethernet eth0: PHY [8000f00.mdio:00] driver [TI DP83867] (irq=POLL)
      [   68.053779] am65-cpsw-nuss 8000000.ethernet eth0: configuring for phy/rgmii-rxid link mode
      [   68.214438] OOM killer enabled.
      [   68.217581] Restarting tasks ... done.
      [   68.222831] random: crng reseeded on system resumption
      [   68.228121] k3-dsp-rproc 7e000000.dsp: Core is off in resume
      [   68.233990] remoteproc remoteproc0: powering up 7e000000.dsp
      [   68.239783] remoteproc remoteproc0: Booting fw image am62a-c71_0-fw, size 8391984
      [   68.254785] k3-dsp-rproc 7e000000.dsp: booting DSP core using boot addr = 0x9a000000
      [   68.262806] rproc-virtio rproc-virtio.7.auto: assigned reserved memory node c7x-dma-memory@99800000
      [   68.273026] virtio_rpmsg_bus virtio0: rpmsg host is online
      [   68.274647] virtio_rpmsg_bus virtio0: creating channel ti.ipc4.ping-pong addr 0xd
      [   68.278683] rproc-virtio rproc-virtio.7.auto: registered virtio0 (type 7)
      [   68.286349] virtio_rpmsg_bus virtio0: creating channel rpmsg_chrdev addr 0xe
      [   68.292879] remoteproc remoteproc0: remote processor 7e000000.dsp is now up
      [   68.307022] platform 79000000.r5f: Core is off in resume
      [   68.312378] remoteproc remoteproc1: powering up 79000000.r5f
      [   68.318064] remoteproc remoteproc1: Booting fw image am62a-mcu-r5f0_0-fw, size 53172
      [   68.326761] rproc-virtio rproc-virtio.8.auto: assigned reserved memory node r5f-dma-memory@9b800000
      [   68.336811] virtio_rpmsg_bus virtio1: rpmsg host is online
      [   68.337372] virtio_rpmsg_bus virtio1: creating channel ti.ipc4.ping-pong addr 0xd
      [   68.342463] rproc-virtio rproc-virtio.8.auto: registered virtio1 (type 7)
      [   68.350242] virtio_rpmsg_bus virtio1: creating channel rpmsg_chrdev addr 0xe
      [   68.356706] remoteproc remoteproc1: remote processor 79000000.r5f is now up
      [   68.370906] PM: suspend exit

.. ifconfig:: CONFIG_part_variant in ('AM62PX')

   .. code-block:: console

      root@am62pxx-evm:~# rtcwake -s 10 -m mem
      rtcwake: wakeup from "mem" using /dev/rtc0 at Thu Jan  1 00:01:06 1970
      [   34.312057] PM: suspend entry (deep)
      [   34.315781] Filesystems sync: 0.000 seconds
      [   34.333057] Freezing user space processes
      [   34.338700] Freezing user space processes completed (elapsed 0.001 seconds)
      [   34.345697] OOM killer disabled.
      [   34.348924] Freezing remaining freezable tasks
      [   34.354679] Freezing remaining freezable tasks completed (elapsed 0.001 seconds)
      [   34.362078] printk: Suspending console(s) (use no_console_suspend to debug)
      [   34.377118] ti-sci 44043000.system-controller: ti_sci_cmd_set_device_constraint: device: 179: state: 1: ret 0
      [   34.377267] ti-sci 44043000.system-controller: ti_sci_cmd_set_device_constraint: device: 178: state: 1: ret 0
      [   34.378162] am65-cpsw-nuss 8000000.ethernet eth0: Link is Down
      [   34.387141] omap8250 2800000.serial: PM domain pd:146 will not be powered off
      [   34.387736] ti-sci 44043000.system-controller: ti_sci_cmd_set_device_constraint: device: 117: state: 1: ret 0
      [   34.416958] remoteproc remoteproc0: stopped remote processor 79000000.r5f
      [   34.420565] Disabling non-boot CPUs ...
      [   34.422781] psci: CPU1 killed (polled 0 ms)
      [   34.426363] psci: CPU2 killed (polled 0 ms)
      [   34.429526] psci: CPU3 killed (polled 0 ms)
      [   34.430459] Enabling non-boot CPUs ...
      [   34.430798] Detected VIPT I-cache on CPU1
      [   34.430841] GICv3: CPU1: found redistributor 1 region 0:0x00000000018a0000
      [   34.430895] CPU1: Booted secondary processor 0x0000000001 [0x410fd034]
      [   34.431987] CPU1 is up
      [   34.432232] Detected VIPT I-cache on CPU2
      [   34.432262] GICv3: CPU2: found redistributor 2 region 0:0x00000000018c0000
      [   34.432306] CPU2: Booted secondary processor 0x0000000002 [0x410fd034]
      [   34.433233] CPU2 is up
      [   34.433485] Detected VIPT I-cache on CPU3
      [   34.433515] GICv3: CPU3: found redistributor 3 region 0:0x00000000018e0000
      [   34.433557] CPU3: Booted secondary processor 0x0000000003 [0x410fd034]
      [   34.434504] CPU3 is up
      [   34.434948] ti-sci 44043000.system-controller: ti_sci_resume: wakeup source: 0x50
      [   34.447824] am65-cpsw-nuss 8000000.ethernet: set new flow-id-base 19
      [   34.463954] am65-cpsw-nuss 8000000.ethernet eth0: PHY [8000f00.mdio:00] driver [TI DP83867] (irq=POLL)
      [   34.463980] am65-cpsw-nuss 8000000.ethernet eth0: configuring for phy/rgmii-rxid link mode
      [   34.477401] am65-cpsw-nuss 8000000.ethernet eth1: PHY [8000f00.mdio:01] driver [TI DP83867] (irq=POLL)
      [   34.477414] am65-cpsw-nuss 8000000.ethernet eth1: configuring for phy/rgmii-rxid link mode
      [   34.661705] OOM killer enabled.
      [   34.664848] Restarting tasks ... done.
      [   34.670624] random: crng reseeded on system resumption
      [   34.676468] platform 79000000.r5f: Core is off in resume
      [   34.681906] remoteproc remoteproc0: powering up 79000000.r5f
      [   34.687692] remoteproc remoteproc0: Booting fw image am62p-mcu-r5f0_0-fw, size 58344
      [   34.699283] rproc-virtio rproc-virtio.5.auto: assigned reserved memory node mcu-r5fss-dma-memory-region@9b800000
      [   34.710642] virtio_rpmsg_bus virtio0: rpmsg host is online
      [   34.716279] virtio_rpmsg_bus virtio0: creating channel ti.ipc4.ping-pong addr 0xd
      [   34.717435] rproc-virtio rproc-virtio.5.auto: registered virtio0 (type 7)
      [   34.724381] virtio_rpmsg_bus virtio0: creating channel rpmsg_chrdev addr 0xe
      [   34.731147] remoteproc remoteproc0: remote processor 79000000.r5f is now up
      [   34.754176] PM: suspend exit

.. ifconfig:: CONFIG_part_variant in ('AM62LX')

   .. code-block:: console

      root@am62lxx-evm:~# rtcwake -m mem -s 10
      rtcwake: assuming RTC uses UTC ...
      rtcwake: wakeup from "mem" using /dev/rtc0 at Thu Jan  1 02:06:12 1970
      [ 7534.555940] PM: suspend entry (deep)
      [ 7534.559774] Filesystems sync: 0.000 seconds
      [ 7534.568106] Freezing user space processes
      [ 7534.580558] Freezing user space processes completed (elapsed 0.002 seconds)
      [ 7534.587612] OOM killer disabled.
      [ 7534.590854] Freezing remaining freezable tasks
      [ 7534.596807] Freezing remaining freezable tasks completed (elapsed 0.001 seconds)
      [ 7534.604258] printk: Suspending console(s) (use no_console_suspend to debug)
      [ 7534.635925] Disabling non-boot CPUs ...
      [ 7534.638135] psci: CPU1 killed (polled 4 ms)
      [ 7534.640151] Enabling non-boot CPUs ...
      [ 7534.700453] Detected VIPT I-cache on CPU1
      [ 7534.700515] GICv3: CPU1: found redistributor 1 region 0:0x0000000001860000
      [ 7534.700583] CPU1: Booted secondary processor 0x0000000001 [0x410fd034]
      [ 7534.701870] CPU1 is up
      [ 7534.703079] k3_wkup_src_notify wkup-src-notify: wakeup source:0x80, pin:0xff, mode:0x0
      [ 7534.727317] am65-cpsw-nuss 8000000.ethernet: set new flow-id-base 96
      [ 7534.741012] am65-cpsw-nuss 8000000.ethernet eth0: PHY [8000f00.mdio:00] driver [TI DP83867] (irq=POLL)
      [ 7534.741893] am65-cpsw-nuss 8000000.ethernet eth0: configuring for phy/rgmii-rxid link mode
      [ 7534.755579] am65-cpsw-nuss 8000000.ethernet eth1: PHY [8000f00.mdio:01] driver [TI DP83867] (irq=POLL)
      [ 7534.756451] am65-cpsw-nuss 8000000.ethernet eth1: configuring for phy/rgmii-rxid link mode
      [ 7534.841474] OOM killer enabled.
      [ 7534.844637] Restarting tasks: Starting
      [ 7534.850878] Restarting tasks: Done
      [ 7534.854487] random: crng reseeded on system resumption
      [ 7534.859927] PM: suspend exit

.. ifconfig:: CONFIG_part_variant in ('AM62X', 'AM62AX', 'AM62PX', 'AM62DX')

   .. note::

      The system will enter the mode selected by DM on the basis on existing constraints.

.. _pm_mcu_gpio_wakeup:

*************
MCU/WKUP GPIO
*************

.. ifconfig:: CONFIG_part_variant in ('AM62LX')

   .. note::

      AM62L does not have MCU GPIO, but WKUP GPIO is available.

   One of the most common ways to wakeup a system is by using some I/O activity.
   I/O activity on the WKUP GPIOs can wakeup the system when the WKUP GPIO
   controller is configured as a wakeup source. Refer to the ``wkup_gpio_key`` node
   in
   `k3-am62l3-evm-lpm-wkup-sources.dtso <https://git.ti.com/cgit/ti-linux-kernel/ti-linux-kernel/tree/arch/arm64/boot/dts/ti/k3-am62l3-evm-lpm-wkup-sources.dtso?h=12.02.00.07>`__
   to use as a template to configure the desired WKUP GPIO as a wakeup capable
   GPIO.

   A brief guide to configuring an WKUP GPIO as wakeup:

   1. Add "gpio-keys" as a compatible string, refer to
      `gpio_keys kernel documentation <https://www.kernel.org/doc/Documentation/devicetree/bindings/input/gpio-keys.txt>`__
      for details.

      .. code-block:: dts

         compatible = "gpio-keys";

   2. Set the desired pinctrl.

      .. code-block:: dts

         pinctrl-names = "default";
         pinctrl-0 = <&wake_wkupgpio0_pins_default>;

   3. Setup the interrupt parent as WKUP GPIO, then setup the interrupt.

      .. code-block:: dts

         interrupt-parent = <&wkup_gpio0>;
         interrupts = <0 IRQ_TYPE_EDGE_RISING>;

   4. Create following child node as a ``switch`` node:

      .. code-block:: dts

         switch {
                  label = "WKUPGPIO";
                  linux,code = <143>;
                  gpios = <&wkup_gpio0 0 GPIO_ACTIVE_LOW>;
                  wakeup-source;
         };

      * label: Descriptive name of the switch node. If the WKUP GPIO node is setup
        correctly, the label will appear under :file:`/proc/interrupts`.
      * linux,code: Keycode to emit.
      * gpios: the GPIO required to be used as the gpio-key.
      * wakeup-source:
        `wakeup-source <https://www.kernel.org/doc/Documentation/devicetree/bindings/power/wakeup-source.txt>`__
        property describes devices which have wakeup capability.

   5. To confirm that gpio_keys can wakeup the system from DeepSleep, check
      :file:`/proc/interrupts` for the label:

      .. code-block:: console

         root@<machine>:~# cat /proc/interrupts | grep "WKUPGPIO"
         23:          0          0      GPIO   0 Edge    -davinci_gpio  WKUPGPIO

   The WKUP GPIOs can be used to wakeup the system from DeepSleep because WKUP
   GPIOs are in a power domain that stays ON when the SoC is in DeepSleep.
   Hence, the GPIO controller is able to act as a wakeup source and send a
   wakeup interrupt to the system.

   WKUP GPIO wakeup can only be tested when
   `k3-am62l3-evm-lpm-wkup-sources.dtso <https://git.ti.com/cgit/ti-linux-kernel/ti-linux-kernel/tree/arch/arm64/boot/dts/ti/k3-am62l3-evm-lpm-wkup-sources.dtso?h=12.02.00.07>`__
   overlay is loaded. Refer to :ref:`How to enable DT overlays<howto_dt_overlays>` for more details.
   The WKUP GPIO in the overlay is routed from the WKUP UART. With this
   configuration the WKUP UART is not available as a wakeup source.

   Once the system has entered DeepSleep as shown in the
   :ref:`LPM section<lpm_modes>`, wakeup from ``WKUP_UART0_RXD`` can be
   triggered by entering a keypress on the WKUP UART (/dev/ttyUSB2).

.. ifconfig:: CONFIG_part_variant in ('AM62X', 'AM62AX', 'AM62PX', 'AM62DX')

   One of the most common ways to wakeup a system is by using some I/O activity.
   I/O activity on the MCU GPIOs can wakeup the system when the MCU GPIO
   controller is configured as a wakeup source. In ideal scenarios, the firmware
   running on MCU core is responsible for configuring MCU GPIOs as a wakeup
   source. However, if the application design doesn't rely on the MCU firmware
   then Linux can be used to configure the MCU GPIOs as a wakeup source. Refer
   to the ``mcu_gpio_key`` node in
   `k3-am62x-sk-lpm-wkup-sources.dtso <https://git.ti.com/cgit/ti-linux-kernel/ti-linux-kernel/tree/arch/arm64/boot/dts/ti/k3-am62x-sk-lpm-wkup-sources.dtso?h=12.02.00.07>`__
   to use as a template to configure the desired MCU GPIO as a wakeup capable
   GPIO.

   A brief guide to configuring an MCU GPIO as wakeup:

   1. Add "gpio-keys" as a compatible string, refer to
      `gpio_keys kernel documentation <https://www.kernel.org/doc/Documentation/devicetree/bindings/input/gpio-keys.txt>`__
      for details.

      .. code-block:: dts

         compatible = "gpio-keys";


   2. Set the desired pinctrl.

      .. code-block:: dts

         pinctrl-names = "default";
         pinctrl-0 = <&wake_mcugpio1_pins_default>;

   3. Setup the interrupt parent as MCU_GPIO0, then setup the interrupt.

      .. code-block:: dts

         interrupt-parent = <&mcu_gpio0>;
         interrupts = <4 IRQ_TYPE_EDGE_RISING>;

   4. Create following child node as a ``switch`` node:

      .. code-block:: dts

         switch {
                  label = "MCUGPIO";
                  linux,code = <143>;
                  gpios = <&mcu_gpio0 4 GPIO_ACTIVE_LOW>;
                  wakeup-source;
         };

      * label: Descriptive name of the switch node. If the MCU GPIO node is setup
        correctly, the label will appear under :file:`/proc/interrupts`.
      * linux,code: Keycode to emit.
      * gpios: The GPIO required to be used as the gpio-key.
      * wakeup-source:
        `wakeup-source <https://www.kernel.org/doc/Documentation/devicetree/bindings/power/wakeup-source.txt>`__
        property describes devices which have wakeup capability.

   5. To confirm that gpio_keys can wakeup the system from DeepSleep or MCU
      Only mode, check :file:`/proc/interrupts` for the label:

      .. code-block:: console

         root@<machine>:~# cat /proc/interrupts | grep "MCUGPIO"
         273:          0          0          0          0      GPIO  4 Edge    -davinci_gpio  MCUGPIO

      This indicates that gpio_keys can wake-up the system from DeepSleep or MCU Only mode.

   The MCU GPIOs can be used to wakeup the system from DeepSleep because MCU
   GPIOs are in a power domain that stays ON even when the SoC is in DeepSleep.
   Hence, the GPIO controller is able to act as a wakeup source and send a
   wakeup interrupt to the Device Manager. To understand the role of Device
   Manager, refer to
   :ref:`S/W Architecture of System Suspend<pm_sw_arch>`

   MCU GPIO wakeup can only be tested when
   `k3-am62x-sk-lpm-wkup-sources.dtso <https://git.ti.com/cgit/ti-linux-kernel/ti-linux-kernel/tree/arch/arm64/boot/dts/ti/k3-am62x-sk-lpm-wkup-sources.dtso?h=12.02.00.07>`__
   overlay is loaded. Refer to :ref:`How to enable DT overlays<howto_dt_overlays>` for more details.

   .. ifconfig:: CONFIG_part_variant in ('AM62X', 'AM62AX', 'AM62PX')

      Once the system has entered DeepSleep or MCU Only mode as shown in the
      :ref:`LPM section<lpm_modes>`, wakeup from MCU_SPI0_D1 can be triggered
      by grounding Pin 4 on J8 MCU Header.

   .. ifconfig:: CONFIG_part_variant in ('AM62DX')

      .. note::

         AM62D EVM does not have any MCU GPIOs exposed. WKUP UART can be
         configured as a MCU GPIO wakeup source by disabling the
         target-module@2b300050 in :file:`k3-am62a-wakeup.dtsi`, and then
         using the process as described in this section.

********************
Main I/O Daisy Chain
********************

The system powers off the main domain when the SoC enters a low power mode. The
main domain includes controllers such as Main UART, GPIO, I2C, etc. I/O daisy
chaining is used in order to wakeup the SoC from peripherals that are connected
to powered-off controllers. At the hardware level, all the pads in an SoC are
pinmuxed to dedicated controllers like UART or GPIO.

For example, to wakeup the system from DeepSleep via a key press on Main UART
(used for Linux console logs), then simply configuring the Main UART
controller as a wakeup source wouldn't work. This is because the UART
controller is powered off and wouldn't be able to register any key press as
a wakeup event. However, the UART is still connected at the "pad" level and the
pads can be configured as wakeup sources by setting a specific bit in the pad
register.

For detailed information and sequence please refer to I/O Power Management and
Daisy Chaining section in the TRM.

.. ifconfig:: CONFIG_part_variant in ('AM62X', 'AM62AX', 'AM62PX', 'AM62DX')

   .. note::

      |__PART_FAMILY_DEVICE_NAMES__| supports the ability to wakeup using pad
      based wake event ONLY in DeepSleep or MCU Only Mode. During active
      system usage, even if the wake_enable bit is set the system will be
      unresponsive to any wakeup activity on that pad.

.. ifconfig:: CONFIG_part_variant in ('AM62LX')

   .. note::

      |__PART_FAMILY_DEVICE_NAMES__| supports the ability to wakeup using pad
      based wake event ONLY in DeepSleep. During active system usage, even if
      the wake_enable bit is set the system will be unresponsive to any wakeup
      activity on that pad.

To demonstrate I/O daisy chain wakeup as part of |__PART_FAMILY_DEVICE_NAMES__|
offering, two reference examples are provided:

#. main_uart0 is used where a key press on the Linux console can wakeup the
   system.
#. main_gpio is used where activity on configured GPIO pin can wakeup the
   system.


Main UART
=========

.. ifconfig:: CONFIG_part_variant in ('AM62X')

   To configure UART as an I/O daisy chain wakeup, refer to the
   main_uart0 node in `k3-am62x-sk-common.dtsi <https://git.ti.com/cgit/ti-linux-kernel/ti-linux-kernel/tree/arch/arm64/boot/dts/ti/k3-am62x-sk-common.dtsi?h=12.02.00.07>`_

   .. code-block:: dts

      &main_pmx0 {
         main_uart0_pins_default: main-uart0-default-pins {
            bootph-all;
            pinctrl-single,pins = <
               AM62X_IOPAD(0x1c8, PIN_INPUT, 0) /* (D14/A13) UART0_RXD */
               AM62X_IOPAD(0x1cc, PIN_OUTPUT, 0) /* (E14/E11) UART0_TXD */
            >;
         };

         main_uart0_pins_wakeup: main-uart0-wakeup-pins {
            pinctrl-single,pins = <
               AM62X_IOPAD(0x1c8, PIN_INPUT | PIN_WKUP_EN, 0) /* (D14/A13) UART0_RXD */
               AM62X_IOPAD(0x1cc, PIN_OUTPUT, 0) /* (E14/E11) UART0_TXD */
            >;
         };
      };

      &main_uart0 {
         bootph-all;
         status = "okay";
         pinctrl-names = "default", "wakeup";
         pinctrl-0 = <&main_uart0_pins_default>;
         pinctrl-1 = <&main_uart0_pins_wakeup>;
         wakeup-source = <&system_deep_sleep>,
                         <&system_mcu_only>,
                         <&system_standby>;
      };

.. ifconfig:: CONFIG_part_variant in ('AM62AX')

   To configure UART as an I/O daisy chain wakeup, refer to the
   main_uart0 node in `k3-am62a7-sk.dts <https://git.ti.com/cgit/ti-linux-kernel/ti-linux-kernel/tree/arch/arm64/boot/dts/ti/k3-am62a7-sk.dts?h=12.02.00.07>`_

   .. code-block:: dts

      &main_pmx0 {
         main_uart0_pins_default: main-uart0-default-pins {
            pinctrl-single,pins = <
               AM62AX_IOPAD(0x1c8, PIN_INPUT, 0) /* (E14) UART0_RXD */
               AM62AX_IOPAD(0x1cc, PIN_OUTPUT, 0) /* (D15) UART0_TXD */
            >;
            bootph-all;
	 };

         main_uart0_pins_wakeup: main-uart0-wakeup-pins {
            pinctrl-single,pins = <
               AM62AX_IOPAD(0x1c8, PIN_INPUT | PIN_WKUP_EN, 0) /* (E14) UART0_RXD */
               AM62AX_IOPAD(0x1cc, PIN_OUTPUT, 0) /* (D15) UART0_TXD */
            >;
         };
      };

      &main_uart0 {
         status = "okay";
         pinctrl-names = "default", "wakeup";
         pinctrl-0 = <&main_uart0_pins_default>;
         pinctrl-1 = <&main_uart0_pins_wakeup>;
         wakeup-source = <&system_deep_sleep>,
                         <&system_mcu_only>,
                         <&system_standby>;
         bootph-all;
      };

.. ifconfig:: CONFIG_part_variant in ('AM62PX')

   To configure UART as an I/O daisy chain wakeup, refer to the
   main_uart0 node in `k3-am62p5-sk.dts <https://git.ti.com/cgit/ti-linux-kernel/ti-linux-kernel/tree/arch/arm64/boot/dts/ti/k3-am62p5-sk.dts?h=12.02.00.07>`_

   .. code-block:: dts

      &main_pmx0 {
         main_uart0_pins_default: main-uart0-default-pins {
            pinctrl-single,pins = <
               AM62PX_IOPAD(0x1c8, PIN_INPUT, 0)	/* (A22) UART0_RXD */
               AM62PX_IOPAD(0x1cc, PIN_OUTPUT, 0)	/* (B22) UART0_TXD */
            >;
            bootph-all;
         };

         main_uart0_pins_wakeup: main-uart0-wakeup-pins {
            pinctrl-single,pins = <
               AM62PX_IOPAD(0x1c8, PIN_INPUT | PIN_WKUP_EN, 0)	/* (A22) UART0_RXD */
               AM62PX_IOPAD(0x1cc, PIN_OUTPUT, 0)	/* (B22) UART0_TXD */
            >;
         };

      &main_uart0 {
         pinctrl-names = "default", "wakeup";
         pinctrl-0 = <&main_uart0_pins_default>;
         pinctrl-1 = <&main_uart0_pins_wakeup>;
         wakeup-source = <&system_deep_sleep>,
                         <&system_mcu_only>,
                         <&system_standby>;
         status = "okay";
         bootph-all;
      };

.. ifconfig:: CONFIG_part_variant in ('AM62LX')

   To configure UART as an I/O daisy chain wakeup, refer to the
   main_uart0 node in `k3-am62l3-evm.dts <https://git.ti.com/cgit/ti-linux-kernel/ti-linux-kernel/tree/arch/arm64/boot/dts/ti/k3-am62l3-evm.dts?h=12.02.00.07>`_

   .. code-block:: dts

      &pmx0 {
         uart0_pins_default: uart0-default-pins {
            pinctrl-single,pins = <
               AM62LX_IOPAD(0x01b4, PIN_INPUT, 0) /* (D13) UART0_RXD */
               AM62LX_IOPAD(0x01b8, PIN_OUTPUT, 0) /* (C13) UART0_TXD */
            >;
            bootph-all;
         };

         uart0_pins_wakeup: uart0-wakeup-pins {
            pinctrl-single,pins = <
               AM62LX_IOPAD(0x01b4, PIN_INPUT | PIN_WKUP_EN, 0) /* (D13) UART0_RXD */
               AM62LX_IOPAD(0x01b8, PIN_OUTPUT, 0) /* (C13) UART0_TXD */
            >;
         };
      };

      &uart0 {
         pinctrl-0 = <&uart0_pins_default>;
         pinctrl-1 = <&uart0_pins_wakeup>;
         pinctrl-names = "default", "wakeup";
         wakeup-source;
         status = "okay";
         bootph-all;
      };

.. ifconfig:: CONFIG_part_variant in ('AM62DX')

   To configure UART as an I/O daisy chain wakeup, refer to the
   main_uart0 node in `k3-am62d2-evm.dts <https://git.ti.com/cgit/ti-linux-kernel/ti-linux-kernel/tree/arch/arm64/boot/dts/ti/k3-am62d2-evm.dts?h=12.02.00.07>`_

   .. code-block:: dts

      &main_pmx0 {
         main_uart0_pins_default: main-uart0-default-pins {
            pinctrl-single,pins = <
               AM62DX_IOPAD(0x01c8, PIN_INPUT, 0) /* (E14) UART0_RXD */
               AM62DX_IOPAD(0x01cc, PIN_OUTPUT, 0) /* (D15) UART0_TXD */
            >;
            bootph-all;
         };

         main_uart0_pins_wakeup: main-uart0-wakeup-pins {
            pinctrl-single,pins = <
               AM62DX_IOPAD(0x01c8, PIN_INPUT | PIN_WKUP_EN, 0) /* (E14) UART0_RXD */
               AM62DX_IOPAD(0x01cc, PIN_OUTPUT, 0) /* (D15) UART0_TXD */
            >;
         };
      };

      &main_uart0 {
         status = "okay";
         pinctrl-names = "default", "wakeup";
         pinctrl-0 = <&main_uart0_pins_default>;
         pinctrl-1 = <&main_uart0_pins_wakeup>;
         wakeup-source = <&system_deep_sleep>,
                         <&system_mcu_only>,
                         <&system_standby>;
         bootph-all;
      };

In the above code, a "wakeup" pinctrl state is defined for main_uart0. The
"wakeup" pinctrl state sets the  WKUP_EN flag on the desired padconfig register,
which allows the pad to act as a wakeup source. During suspend, the Linux
8250_omap serial driver switches from the "default" pinctrl state to the "wakeup"
pinctrl state.

This configures UART to act as a wakeup source, and a *key press* on same
terminal should trigger a wakeup from LPM.

Any UART can be chosen according to application requirements.


Main GPIO
=========

Configuring Main GPIO as an I/O daisy chain wakeup source requires a
combination of gpio-keys with a chained IRQ in the pinctrl driver. Setting the
29th bit in the desired padconfig register, allows the pad to act as a wakeup
source by triggering a wake IRQ in DeepSleep states.

.. ifconfig:: CONFIG_part_variant in ('AM62X', 'AM62AX', 'AM62PX', 'AM62DX')

   The reference configuration for Main GPIO wakeup can be found under
   gpio_key node in
   `k3-am62x-sk-lpm-wkup-sources.dtso <https://git.ti.com/cgit/ti-linux-kernel/ti-linux-kernel/tree/arch/arm64/boot/dts/ti/k3-am62x-sk-lpm-wkup-sources.dtso?h=12.02.00.07#n22>`__

      .. code-block:: dts

         gpio_key {
            compatible = "gpio-keys";
            autorepeat;
            pinctrl-names = "default";
            pinctrl-0 = <&main_gpio1_pins_default>;
            switch {
               label = "WKGPIO";
               linux,code = <KEY_WAKEUP>;
               interrupts-extended = <&main_gpio1 10 IRQ_TYPE_EDGE_RISING>,
                  <&main_pmx0 0x1a0>;
               interrupt-names = "irq", "wakeup";
            };
         };

   The IRQ is chained to the pinctrl driver using the second
   interrupts-extended entry. The wake IRQ framework in Linux works so that the
   second entry gets marked as a wakeup source, and then the pinctrl driver is
   informed that the pad, 0x1a0 in this case, is to be configured as a wakeup
   pad when system enters DeepSleep.

   Main GPIO wakeup can only be tested when
   `k3-am62x-sk-lpm-wkup-sources.dtso <https://git.ti.com/cgit/ti-linux-kernel/ti-linux-kernel/tree/arch/arm64/boot/dts/ti/k3-am62x-sk-lpm-wkup-sources.dtso?h=12.02.00.07>`__
   overlay is loaded. Please refer to :ref:`How to enable DT overlays<howto_dt_overlays>` for more details.

   To use main_gpio as a wakeup source, ensure gpio is a wake-irq in
   :file:`/proc/interrupts`:

   .. code-block:: console

      root@<machine>:~# grep wakeup /proc/interrupts
      531:          0          0          0          0   pinctrl 416 Edge      WKGPIO:wakeup

   .. ifconfig:: CONFIG_part_variant in ('AM62X', 'AM62AX', 'AM62PX')

      Once the system has entered DeepSleep or MCU Only mode as shown in the
      :ref:`LPM section<lpm_modes>`, wakeup from MAIN GPIO1_10 can be triggered
      by grounding Pin 33 on J3 User Expansion Connector.

   .. ifconfig:: CONFIG_part_variant in ('AM62DX')

      .. note::

         AM62D EVM does not have any Main GPIOs exposed. Main UART4 can be
         configured as a Main GPIO wakeup source by using the process as
         described in this section.

.. ifconfig:: CONFIG_part_variant in ('AM62LX')

   The reference configuration for Main GPIO wakeup can be found under
   gpio_key node in
   `k3-am62l3-evm.dts <https://git.ti.com/cgit/ti-linux-kernel/ti-linux-kernel/tree/arch/arm64/boot/dts/ti/k3-am62l3-evm.dts?h=12.02.00.07#n74>`__

      .. code-block:: dts

         gpio_key {
            compatible = "gpio-keys";
            autorepeat;
            pinctrl-names = "default";
            pinctrl-0 = <&usr_button_pins_default>;
            switch {
               label = "User Key";
               linux,code = <BTN_0>;
               interrupts-extended = <&main_gpio0 90 IRQ_TYPE_EDGE_RISING>,
                  <&main_pmx0 0x1ac>;
               interrupt-names = "irq", "wakeup";
            };
         };

   The IRQ is chained to the pinctrl driver using the second
   interrupts-extended entry. The wake IRQ framework in Linux works so that the
   second entry gets marked as a wakeup source, and then the pinctrl driver is
   informed that the pad, 0x1ac in this case, is to be configured as a wakeup
   pad when system enters DeepSleep.

   To use main_gpio as a wakeup source, ensure gpio is a wake-irq in
   :file:`/proc/interrupts`:

   .. code-block:: console

      root@<machine>:~# grep wakeup /proc/interrupts
      299:          0          0   pinctrl 428 Edge      User Key:wakeup

   Once the system has entered DeepSleep as shown in the
   :ref:`LPM section<lpm_modes>`, wakeup from MAIN GPIO0_90 can be triggered
   by pressing button SW5.

************************
WKUP I/O Daisy Chain
************************

.. ifconfig:: CONFIG_part_variant in ('AM62X', 'AM62AX', 'AM62PX', 'AM62DX')

   This wakeup source is not applicable for |__PART_FAMILY_DEVICE_NAMES__|.

.. ifconfig:: CONFIG_part_variant in ('AM62LX')

   In low power states such as RTC + I/O + DDR or RTC Only, the entire SoC is
   off except for RTC and RTC I/O pins. The controllers of the peripherals that
   own the I/O pins are powered off, but I/O daisy chaining can be used to
   wakeup the SoC.

   At the hardware level, all the peripherals are connected to the pads. The pads
   can be configured to allow for wakeup from the peripheral. Set the WKUP_EN pin
   on the corresponding pad of the peripheral in order to enable I/O daisy
   chaining.

   To find which pins can be used for WKUP I/O daisy chain for certain low
   power modes, refer to the "Power Modes" section of the TRM.

WKUP UART I/O Daisy Chain
=========================

.. ifconfig:: CONFIG_part_variant in ('AM62LX')

   To demonstrate WKUP I/O daisy chain, the WKUP UART is used as an example.

   Configure the WKUP UART to use I/O daisy chain by setting the WKUP_EN bit on
   its corresponding padconfig. The padconfig address can be found in the
   data sheet.

   .. code-block:: console

      root@am62lxx-evm:~# devmem2 0x4084000 w 0x20050000
      /dev/mem opened.
      Memory mapped at address 0xffff81001000.
      Read at address  0x04084000 (0xffff81001000): 0x00054000
      Write at address 0x04084000 (0xffff81001000): 0x20050000, readback 0x20050000

   Enter the intended low power mode, then the system can wakeup from a keypress
   on the WKUP UART (``/dev/ttyUSB2``).

*********
WKUP UART
*********

The UART in WKUP domain is capable of waking up the system.

In order to use WKUP UART as a wakeup source, it needs to be configured
in a generic way using the ti-sysc interconnect target module driver.
The reference configuration can be found under target-module in
`k3-am62-wakeup.dtsi <https://git.ti.com/cgit/ti-linux-kernel/ti-linux-kernel/tree/arch/arm64/boot/dts/ti/k3-am62-wakeup.dtsi?h=12.02.00.07#n46>`__

.. ifconfig:: CONFIG_part_variant in ('AM62X', 'AM62AX', 'AM62PX', 'AM62DX')

   WKUP UART is generally available on the third serial port
   (/dev/ttyUSB2) and by default it only shows output from DM R5.

.. ifconfig:: CONFIG_part_variant in ('AM62LX')

   WKUP UART is generally available on the third serial port
   (/dev/ttyUSB2).

Once the system has entered the specified low power mode as shown in the
:ref:`LPM section<lpm_modes>`, wakeup from WKUP UART can be triggered
by doing *any key press* on the WKUP UART terminal. No output will be
visible on the WKUP UART terminal, but Linux resume messages will be
printed on the MAIN UART terminal.


******************
USB Wakeup methods
******************

System wakeup is possible through the USB events in both Host and Device mode.

Host Mode Wakeup Events
=======================

The USB wakeup events in Host mode are described below:

Wakeup via a device connect event
---------------------------------

Follow the steps described in :ref:`LPM section<lpm_modes>` to enter desired
low power mode.

Now plug in a USB device to one of the port on the board and the system should wakeup. Post wakeup, the device would show up enumerated.
This can be checked by below command before and after suspending and waking up the system.

.. code-block:: console

  # lsusb -t

Wakeup via a device disconnect event
------------------------------------

Plug in a USB device to one of the port on the board and check that the device is enumerated by executing the below command.

.. code-block:: console

  # lsusb -t

Follow the steps described in :ref:`LPM section<lpm_modes>` to enter desired
low power mode.

Once the system is suspended, disconnect the USB device from the board and this should wakeup the system.
The device will not show up in list of USB enumerated devices. This can be verified by executing

.. code-block:: console

  # lsusb -t

Via Remote wakeup event
-----------------------

Use a device that supports USB suspend/resume and ensure that the USB device can suspend and resume correctly.
For a example a Logitech USB keyboard that supports suspend/resume. Follow below steps to check whether the keyboard is capable
to trigger a remote wakeup event to system.

Assuming the USB keyboard device is at /sys/bus/usb/devices/1-1/, enable USB autosuspend and wakeup

.. code-block:: console

   # echo auto > /sys/bus/usb/devices/1-1/power/control
   # echo enabled > /sys/bus/usb/devices/1-1/power/wakeup

Allow for two seconds of inactivity and check the runtime power status of the keyboard.
It should show "suspended", indicating that the keyboard has entered into suspend state.

.. code-block:: console

   # cat /sys/bus/usb/devices/1-1/power/runtime_status

Now press a key on the keyboard and check the runtime power status and it would come back to "active".

.. code-block:: console

   # cat /sys/bus/usb/devices/1-1/power/runtime_status

Follow the steps described in :ref:`LPM section<lpm_modes>` to enter desired
low power mode.

And once in suspended state, trigger system wakeup via remote wakeup event by typing keys on the keyboard. The system would wakeup.
And USB keyboard would still be present in the system's list of USB enumerated devices and this can be verified by executing

.. code-block:: console

   # lsusb -t

Device Mode Wakeup Events
=========================

Wakeup via connect event
------------------------

Load a USB gadget driver such as g_zero

.. code-block:: console

   # modprobe g_zero

Follow the steps described in :ref:`LPM section<lpm_modes>` to put the system enter desired
low power mode.

Once the system has entered the suspend state, plug a cable from a different Host system to the board's USB DRP port.
This should wakeup the system and gadget will be enumerated on the Host. Enumeration of the gadget on the Host system can be verified by executing the
below command on the Host system

.. code-block:: console

   # lsusb -t


********************
MCU IPC based Wakeup
********************

.. ifconfig:: CONFIG_part_variant in ('AM62LX')

   MCU IPC wakeup is not supported on AM62LX.

.. ifconfig:: CONFIG_part_variant in ('AM62X', 'AM62AX', 'AM62PX', 'AM62DX')

   It's possible to use IPC based wakeup events from the MCU core. For details on how to implement this
   from the firmware side, please refer to the relevant documentation:

   .. ifconfig:: CONFIG_part_variant in ('AM62X')

      `MCU+ SDK for AM62x <https://software-dl.ti.com/mcu-plus-sdk/esd/AM62X/12_02_00_28/exports/docs/api_guide_am62x/index.html>`__

   .. ifconfig:: CONFIG_part_variant in ('AM62AX')

      `MCU+ SDK for AM62Ax <https://software-dl.ti.com/mcu-plus-sdk/esd/AM62AX/11_01_00_16/exports/docs/api_guide_am62ax/index.html>`__

   .. ifconfig:: CONFIG_part_variant in ('AM62PX')

      `MCU+ SDK for AM62Px <https://software-dl.ti.com/mcu-plus-sdk/esd/AM62PX/12_02_00_28/exports/docs/api_guide_am62px/device/am62px/main_page.html>`__

   .. ifconfig:: CONFIG_part_variant in ('AM62DX')

      `MCU+ SDK for AM62Dx <https://software-dl.ti.com/mcu-plus-sdk/esd/AM62DX/12_02_00_13/exports/docs/api_guide_am62dx/device/am62dx/main_page.html>`__

   To use MCU IPC based wakeup, system should be placed into MCU Only mode
   as shown in the :ref:`LPM section<pm_mcu_only>`.

   Once the SoC enters MCU Only mode, the following log should be printed
   on the MCU UART (in most cases it will be /dev/ttyUSB3)

   .. code-block:: text

      [IPC RPMSG ECHO] Next MCU mode is 1
      [IPC RPMSG ECHO] Suspend request to MCU-only mode received
      [IPC RPMSG ECHO] Press a single key on this terminal to resume the kernel from MCU only mode

   Any *key press* on the same terminal should trigger a wakeup from MCU Only
   mode and the following message printed:

   .. code-block:: text

      [IPC RPMSG ECHO] Main domain resumed due to MCU UART

.. _pm_wakeup_sources_can:

*******************
CAN I/O Daisy Chain
*******************

.. ifconfig:: CONFIG_part_variant in ('AM62LX')

   CAN wakeup is not supported on AM62LX.

.. ifconfig:: CONFIG_part_variant in ('AM62X', 'AM62AX', 'AM62PX', 'AM62DX')

   .. ifconfig:: CONFIG_part_variant in ('AM62DX')

      .. important::

         The CAN pins are NOT exposed on the AM62D EVM, so they are not
         available for use as a physical wakeup source. However, to enter
         :ref:`Partial I/O LPM<pm_partial_io>` CAN I/O needs to be enabled.

   CAN pins can be used to wake the system from any supported low power mode.
   To enable this, in the device tree configure a "wakeup" pinctrl state that sets
   the WKUP_EN flag (29th bit) on the desired padconfig register. This allows the
   mcan driver to switch to the wakeup state during suspend.

   Refer to the mcu_mcan0 and mcu_mcan1 nodes in
   `k3-am62x-sk-lpm-wkup-sources.dtso <https://git.ti.com/cgit/ti-linux-kernel/ti-linux-kernel/tree/arch/arm64/boot/dts/ti/k3-am62x-sk-lpm-wkup-sources.dtso?h=12.02.00.07>`__
   for a complete example:

   .. code-block:: dts

      &mcu_pmx0 {
           mcu_mcan0_rx_pins_wakeup: mcu-mcan0-rx-pins-wakeup {
                   pinctrl-single,pins = <
                           AM62X_IOPAD(0x038, PIN_INPUT | WKUP_EN, 0) /* (B3) MCU_MCAN0_RX */
                   >;
           };
      };

      &mcu_mcan0 {
           pinctrl-names = "default", "wakeup";
           pinctrl-0 = <&mcu_mcan0_tx_pins_default>, <&mcu_mcan0_rx_pins_default>;
           pinctrl-1 = <&mcu_mcan0_tx_pins_default>, <&mcu_mcan0_rx_pins_wakeup>;
           status = "okay";
      };


   .. ifconfig:: CONFIG_part_variant in ('AM62X')

      CAN wakeup is enabled by default for the AM62X LP-SK EVM. For all
      other EVMs, the device tree overlay
      `k3-am62x-sk-lpm-wkup-sources.dtso <https://git.ti.com/cgit/ti-linux-kernel/ti-linux-kernel/tree/arch/arm64/boot/dts/ti/k3-am62x-sk-lpm-wkup-sources.dtso?h=12.02.00.07>`__
      is required for testing CAN wakeup. See
      :ref:`How to enable DT overlays<howto_dt_overlays>` for details.

   .. ifconfig:: CONFIG_part_variant in ('AM62AX', 'AM62PX', 'AM62DX')

      Either device tree overlay
      `k3-am62x-sk-lpm-wkup-sources.dtso <https://git.ti.com/cgit/ti-linux-kernel/ti-linux-kernel/tree/arch/arm64/boot/dts/ti/k3-am62x-sk-lpm-wkup-sources.dtso?h=12.02.00.07>`__
      or
      `k3-am62x-sk-lpm-io-ddr-wkup-sources.dtso <https://git.ti.com/cgit/ti-linux-kernel/ti-linux-kernel/tree/arch/arm64/boot/dts/ti/k3-am62x-sk-lpm-io-ddr-wkup-sources.dtso?h=12.02.00.07>`__
      are needed for testing. See
      :ref:`How to enable DT overlays<howto_dt_overlays>` for details.

   Before entering low power mode, enable CAN wakeup using ethtool:

   .. code-block:: console

      root@<machine>:~# ethtool -s mcu_mcan0 wol p
      root@<machine>:~# ethtool -s mcu_mcan1 wol p

   Once the system enters a low power mode, wakeup from mcu_mcan0 or
   mcu_mcan1 can be triggered by grounding Pin 22 or Pin 11 on J8 MCU
   Header, respectively.

*******
RTC I/O
*******

.. ifconfig:: CONFIG_part_variant in ('AM62X', 'AM62AX', 'AM62PX', 'AM62DX')

   This wakeup source is not applicable for |__PART_FAMILY_DEVICE_NAMES__|.

.. ifconfig:: CONFIG_part_variant in ('AM62LX')

   RTC has four external I/O pins that can be used as GPIO pins to wakeup the
   system.

   RTC I/O nodes are set up as GPIO nodes in the device tree. Refer to the
   ``rtc_gpio0`` node in
   `k3-am62l3-evm.dts <https://git.ti.com/cgit/ti-linux-kernel/ti-linux-kernel/tree/arch/arm64/boot/dts/ti/k3-am62l3-evm.dts?h=ti-linux-6.18.y#n39>`__.

   .. code-block:: dts

      rtc_gpio0 {
         compatible = "gpio-keys";
         button-rtc0 {
            label = "rtc_gpio_0";
            wakeup-source;
            linux,code = <KEY_WAKEUP>;
            gpios = <&wkup_rtc0 0 GPIO_ACTIVE_LOW>;
         };
      };

   Check :file:`/proc/interrupts` to see if RTC I/O pins have been set up
   correctly.

   .. code-block:: console

      root@am62lxx-evm:~# cat /proc/interrupts | grep rtc_gpio
      274:          0          0 ti-k3-rtc-gpio   0 Edge      rtc_gpio_0
      275:          0          0 ti-k3-rtc-gpio   1 Edge      rtc_gpio_1
      276:          0          0 ti-k3-rtc-gpio   2 Edge      rtc_gpio_2

RTC I/O Pins 0 and 1
====================

.. ifconfig:: CONFIG_part_variant in ('AM62LX')

   Button SW8 on the EVM is routed to RTC I/O pins 0 and 1. To resume
   using RTC I/O wakeup, press button SW8.

   .. image:: /images/am62l_lpm_rtc_button.jpg
      :width: 600px

   Confirm that the RTC I/O pins woke the system up by checking if the IRQ count
   increased in :file:`/proc/interrupts`.

   .. code-block:: console

      root@am62lxx-evm:~# cat /proc/interrupts | grep rtc_gpio
      274:          1          0 ti-k3-rtc-gpio   0 Edge      rtc_gpio_0
      275:          1          0 ti-k3-rtc-gpio   1 Edge      rtc_gpio_1
      276:          0          0 ti-k3-rtc-gpio   2 Edge      rtc_gpio_2

RTC I/O Pin 2
=============

.. ifconfig:: CONFIG_part_variant in ('AM62LX')

   The WKUP UART can be routed to RTC I/O pin 2 by doing the following in the
   device tree:

   * Disable WKUP UART wakeup by setting the ``wkup_uart0_interconnect`` node to
     "disabled".
   * Set the WKUP_EN bit on the WKUP UART pinctrl.
   * Add the WKUP UART pinctrl to the RTC I/O node with GPIO number 2.

   .. code-block:: dts

      &wkup_uart0_interconnect {
         status = "disabled";
      };

      wkup_uart0_pins_default: wkup-uart0-default-pins {
         pinctrl-single,pins = <
            AM62LX_IOPAD(0x0000, PIN_INPUT | PIN_WKUP_EN, 0) /* (Y22) WKUP_UART0_RXD */
            AM62LX_IOPAD(0x0004, PIN_OUTPUT, 0) /* (AA23) WKUP_UART0_TXD */
         >;
      };

      rtc_gpio2 {
         compatible = "gpio-keys";
         pinctrl-0 = <&wkup_uart0_pins_default>;
         pinctrl-names = "default";
         button-rtc2 {
            label = "rtc_gpio_2";
            wakeup-source;
            linux,code = <KEY_WAKEUP>;
            gpios = <&wkup_rtc0 2 GPIO_ACTIVE_HIGH>;
         }
      };

   Wakeup the system with a keypress on the WKUP UART (``/dev/ttyUSB2``).

   Confirm that the RTC I/O pin woke the system up by checking if the IRQ count
   of ``rtc_gpio_2`` has increased in :file:`/proc/interrupts`.

   .. code-block:: console

      root@am62lxx-evm:~# cat /proc/interrupts | grep rtc_gpio
      274:          0          0 ti-k3-rtc-gpio   0 Edge      rtc_gpio_0
      275:          0          0 ti-k3-rtc-gpio   1 Edge      rtc_gpio_1
      276:          1          0 ti-k3-rtc-gpio   2 Edge      rtc_gpio_2

********************************
Confirming the Wakeup event type
********************************

.. ifconfig:: CONFIG_part_variant in ('AM62LX')

   When the SoC wakes up from any low power mode, the Linux
   ``k3_wkup_src_notify`` driver queries TF-A for the wake source, the pin
   number that triggered the wakeup, and the last low power mode entered.

   The ID of the wake source is reported from the
   WKUP_CTRL_MMR_CFG5_WKUP0_SRC register which is found in the
   `section "WKUP_CTRL_MMR_CFG5_WKUP0_SRC Register" of the TRM <https://www.ti.com/lit/ug/sprujb4a/sprujb4a.pdf>`__.

   .. list-table:: Wakeup Sources
      :widths: auto
      :header-rows: 1

      * - Wakeup Source
        - Source ID

      * - WKUP_I2C0
        - 0x00001

      * - WKUP_USART0
        - 0x00002

      * - WKUP_GPIO0
        - 0x00004

      * - WKUP_TIMER0
        - 0x00020

      * - WKUP_TIMER1
        - 0x00040

      * - WKUP_RTC0
        - 0x00080

      * - USB0_IN_BAND
        - 0x00200

      * - USB1_IN_BAND
        - 0x00400

      * - MAIN_IO_DAISY_CHAIN
        - 0x10000

      * - WKUP_IO_DAISY_CHAIN
        - 0x20000

      * - RTC I/O
        - 0x40000

   The low power mode ID is found in the
   `TI TF-A ti_sci header <https://github.com/TexasInstruments/arm-trusted-firmware/blob/ti-tfa-2.14.y/drivers/ti/ti_sci/ti_sci.h#L287>`__.

   .. list-table:: Low Power Modes
      :widths: auto
      :header-rows: 1

      * - System Mode
        - Mode ID

      * - DeepSleep
        - 0x0

      * - RTC + IO + DDR
        - 0x6

      * - RTC Only
        - 0x7

      * - DSS + DeepSleep
        - 0x8

   The wakeup pin is found in the data sheet by converting the pin number from
   hex to decimal and finding the corresponding PADCONFIG register.

   This information is printed as part of the Linux suspend/resume log:

   .. code-block:: console

      CPU1 is up
      k3_wkup_src_notify wkup-src-notify: wakeup source:0x10000, pin:0x6d, mode:0x0

   In the above example, the wakeup source of 0x10000 is
   ``MAIN_IO_DAISY_CHAIN``. The 0x6d pin refers to PADCONFIG109. This means the
   cause of the wakeup event is ``UART0_RXD``. The mode of 0x0 is the last low
   power mode entered which was DeepSleep.

.. ifconfig:: CONFIG_part_variant in ('AM62X', 'AM62AX', 'AM62PX', 'AM62DX')

   When the SoC wakes up from any Low Power Mode, the Device Manager logs the wake
   reason, the pin number that triggered the wakeup, and the last low power mode
   entered. This wake reason and low power mode can be queried by Linux using the
   `TISCI LPM API <https://downloads.ti.com/tisci/esd/latest/2_tisci_msgs/pm/lpm.html>`__.
   The wakeup pin can be found in the datasheet by converting the pin number from
   hex to decimal and finding the corresponding PADCONFIG register.

   This wake reason is printed as part of the Linux suspend/resume log:

   .. code-block:: console

      [  249.471725] CPU3 is up
      [  249.472314] ti-sci 44043000.system-controller: ti_sci: wakeup source:0x80, pin:0x72, mode:0x1

   In the above example, the wakeup source of 0x80 is ``MAIN_IO``. The 0x72 pin refers
   to PADCONFIG114. This means the cause of the wakeup event is UART0_RXD. The
   mode of 0x1 is the last low power mode entered which was MCU_ONLY.
