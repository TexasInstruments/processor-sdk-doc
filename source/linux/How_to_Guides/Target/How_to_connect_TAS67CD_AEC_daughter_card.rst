.. _tas67cd-aec-daughter-card:

###############################
TAS67CD-AEC daughter card setup
###############################

AM62D-EVM includes 2 Audio Expansion Connectors (AEC1 and AEC2), which you can
use to connect to an audio daughter card such as TAS67CD-AEC.

TAS67CD-AEC is a daughter card that carries two **TAS67524** 50W quad-channel
Class-D amplifiers, referred to as TAS0 and TAS1. Together, they expose 8
channels of audio playback or 8 channels of active noise cancellation (ANC)
low-latency playback. They also provide optional sensing capture, with 8
channels of ``Vpredict`` and 8 channels of ``Isense`` across the two amplifiers.

********************
Hardware connections
********************

To set up the hardware, connect the TAS67CD-AEC daughter card to the AEC1
connector of the AM62D-EVM. Then connect the external PVDD supply through banana
plugs to the PVDD and GND terminals on the lower left of the daughter card, as
shown in the following figure:

.. figure:: /images/AM62D_TAS67CD_AEC_setup.jpg
   :align: center
   :width: 80%

   TAS67CD-AEC daughter card connected to the AEC1 header of the AM62D-EVM

Each channel needs a speaker on its output terminals, which are labeled T0-CH1
to T0-CH4 for TAS0 and T1-CH1 to T1-CH4 for TAS1. The amplifiers test the load
of each channel at startup, and a channel without a speaker stays silent. The
:ref:`Checking the speaker connections <tas67cd-aec-connection-check>` section
has the details.

Set the S1 reset switch to PORZ instead of STATZ. All three LEDs on the lower
left corner of the daughter card must be lit for the card to operate properly.
The LEDs indicate the following:

* **IOVDD**: 1.8V power rail that the AM62D-EVM supplies to the daughter card.
  This LED lights when you power on the AM62D-EVM and connect it to the daughter
  card.
* **PVDD**: The external power supply through the banana plugs. This LED lights
  when you connect the external supply and it is within the operating range of
  the daughter card (4.25V to 18.5V).
* **PORZ**: Power-on-reset signal. This LED lights when the ASoC codec driver
  brings the amplifiers out of reset as part of its initialization sequence.

.. figure:: /images/AM62D_TAS67CD_AEC_leds_s1.jpg
   :align: center
   :width: 80%

   IOVDD, PVDD and PORZ LEDs, and the S1 reset switch, on the daughter card

The overlay defines the ``GPIO1`` pin of each amplifier as a mute input
(``ti,gpio1-function = "mute"``). Switch SW4 on the daughter card controls the
TAS0 mute, and switch SW2 controls the TAS1 mute. Set the switch to HIGH to
play audio and LOW to mute. You can also adjust the overlay to use any other
supported ``gpio1-function``.

.. figure:: /images/AM62D_TAS67CD_AEC_mute_switches.jpg
   :align: center
   :width: 40%

   GPIO1 (mute) switches SW4 (TAS0) and SW2 (TAS1) on the daughter card. HIGH to play audio.

******************
Overlay enablement
******************

The prebuilt images in the SDK do not include the overlay
:file:`k3-am62d-evm-tas67cd-aec.dtbo` that enables the daughter card on the
AM62D-EVM, so it has to be built manually. The SDK kernel source includes the
overlay source, :file:`k3-am62d-evm-tas67cd-aec.dtso`, which can be built from
the SDK installer and then copied to the board.

#. On the host, build the overlay from the root of the SDK installer:

   .. code-block:: console

      $ cd <path to linux installer>
      $ make linux-dtbs KERNEL_DEVICETREE=ti/k3-am62d-evm-tas67cd-aec.dtbo

   The :command:`linux-dtbs` target uses the SDK toolchain and builds with
   ``DTC_FLAGS=-@``. The default list of the target does not include this
   overlay, so the command sets ``KERNEL_DEVICETREE`` explicitly. The result is:

   .. code-block:: text

      board-support/ti-linux-kernel-<version>/arch/arm64/boot/dts/ti/k3-am62d-evm-tas67cd-aec.dtbo

#. Copy the overlay to the :file:`/boot/dtb/ti` directory of the root
   filesystem on the board. With the board on the network, :command:`scp` can
   do the copy:

   .. code-block:: console

      $ scp board-support/ti-linux-kernel-<version>/arch/arm64/boot/dts/ti/k3-am62d-evm-tas67cd-aec.dtbo root@<ip-addr-of-evm>:/boot/dtb/ti/

   Without network access, the file can be copied to :file:`/boot/dtb/ti` under
   the root partition of the SD card instead, as described in the
   :ref:`How to enable DT overlays in Linux <howto_dt_overlays>` guide.

#. Enable the overlay by updating the ``name_overlays`` variable in the
   :file:`uEnv.txt` file under the BOOT partition on your SD card.

   .. code-block:: text

      name_overlays=ti/k3-am62d-evm-tas67cd-aec.dtbo

#. Reboot the board. The ASoC driver registers the card as ``TAS67CD-AEC``, with
   the card ID ``TAS67CDAEC``, and the card shows up in the output of
   :command:`aplay` and :command:`arecord`:

   .. code-block:: console

      root@am62dxx-evm:~# aplay -l
      root@am62dxx-evm:~# arecord -l

.. note::

   This overlay uses the AEC1 connector, as AEC2 shares the same McASP2 pins
   with the onboard TAD5212 DACs and PCM6240 ADCs. An AEC2 overlay is not
   provided, but you can create one by modifying the AEC1 overlay to use McASP2
   instead and disabling the onboard TAD5212 and PCM6240 nodes.

**********************************************
Playing audio on the TAS67CD-AEC daughter card
**********************************************

Only the channels that have a speaker connected produce audio.

The amplifier settings, such as the volume, are :command:`amixer` controls on
the ``TAS67CDAEC`` card. The control names start with ``TAS0`` or ``TAS1``,
which selects the amplifier. The `TAS675x codec mixer controls
<https://docs.kernel.org/sound/codecs/tas675x.html>`__ page in the Linux kernel
documentation lists the controls, such as ``CHx Digital Playback Volume`` and
``Analog Playback Volume``, with their ranges.

The ``TAS67CD-AEC`` card exposes two PCM devices, both on McASP1. The kernel
numbers the PCM devices in the order of the front-ends (FE) in the ``links``
property of the sound card node. FE0 handles playback, so device 0 is the
playback device. FE1 handles capture, so device 1 is the capture device. The
audio, ANC and feedback DAIs of the amplifiers are internal back-ends.
:command:`aplay -l` and :command:`arecord -l` do not list them.

The card number can change between boots, depending on the probe order of the
sound cards, so the commands here address the card by its ID instead. The ID is
the card name without the hyphen, ``TAS67CDAEC``. The following :command:`aplay`
command plays a .WAV file, for example one with 8 channels at 48 kHz, on the
TAS67CD-AEC playback device:

.. code-block:: console

   root@am62dxx-evm:~# aplay -D hw:CARD=TAS67CDAEC,DEV=0 <path_to_wav_file>

You can also check out the :ref:`Audio Linux Driver Guide <Audio_User_Guide>`
for more information about using :command:`aplay`.

.. note::

   The capture device is not meant for capturing audio. It carries the voltage
   and current feedback data from both amplifiers, which helps with debugging
   and analysis. With playback already running, :command:`arecord` on the
   TAS67CD-AEC capture device saves this data to a file:

   .. code-block:: console

      root@am62dxx-evm:~# arecord -D hw:CARD=TAS67CDAEC,DEV=1 -c 8 -r 48000 -f S16_LE -d 5 feedback.wav

   The capture sampling rate must match the ongoing playback rate. ``Vpredict`` is
   only available at 48 kHz.

.. _tas67cd-aec-connection-check:

Checking the speaker connections
================================

When the amplifiers start, they run a DC load diagnostic on every channel. A
channel can enter the PLAY state only if the diagnostic reports no short-to-ground
(S2G), short-to-power (S2P), shorted load (SL) or open load (OL) fault. A channel
with one of these faults does not output audio and stays in the load diagnostic
state. For example, a channel with no speaker connected reports an open load
and stays silent, while the channels that have a speaker play normally.

The connection of a channel shows in the ``CHx DC LDG Report`` and
``CHx DC Resistance`` controls of the amplifier, which :command:`amixer` can
read. The `TAS675x codec mixer controls
<https://docs.kernel.org/sound/codecs/tas675x.html>`__ describe both controls
in the load diagnostics section. For example:

.. list-table::
   :header-rows: 1
   :widths: 20 80

   * - Report value
     - Meaning
   * - ``0``
     - No fault reported. If ``DC Resistance`` is also ``0``, the diagnostic has
       not produced a result.
   * - ``2``
     - Open load. No speaker is connected, or the connection is broken.
   * - Other values
     - Short-to-ground (bit 3), short-to-power (bit 2) or shorted load (bit 0).

The ``DC Resistance`` value is in steps of 0.1 ohm. For example, the value 38
means 3.8 ohm. The resistance value is valid only when the report is ``0``
(no faults reported).

*********************
Overlay configuration
*********************

The overlay uses the following AM62D-EVM resources:

.. list-table::
   :header-rows: 1
   :widths: 25 75

   * - Resource
     - Configuration
   * - Audio interface
     - McASP1 on AEC1, ``dsp_b`` format, 16 time-division multiplexing (TDM) slots, McASP is bit clock and frame provider
   * - Clock
     - McASP routes from CDCE6214 output 1 (``&cdce6214 3``)
   * - Control
     - I2C2: TAS0 at ``0x70``, TAS1 at ``0x71``
   * - Playback data
     - AXR0 (shared by TAS0 and TAS1)
   * - Capture data
     - AXR2 (TAS0 sense data), AXR3 (TAS1 sense data)
   * - Standby GPIOs
     - TAS0: GPIO0_33, TAS1: GPIO0_34
   * - Supplies
     - DVDD from the EVM PMIC ``buck3`` (1.8 V). PVDD comes from an external supply, which also feeds VBAT

Each amplifier exposes three digital audio interfaces (DAIs): audio playback,
ANC low-latency playback, and a feedback capture DAI that returns real-time
voltage (``Vpredict``) and current (``Isense``) sense data. The playback and capture
streams share the same SCLK and FSYNC pair in the TAS67524, so both use the same
16-slot TDM layout. Capture uses only 8 of the 16 slots. The following table
summarizes the slot assignment:

.. list-table::
   :header-rows: 1
   :widths: 20 40 40

   * - Slots
     - Playback
     - Capture
   * - 0-3
     - TAS0 audio (AXR0)
     - ``Vpredict`` (AXR2: TAS0, AXR3: TAS1)
   * - 4-7
     - TAS1 audio (AXR0)
     - ``Isense`` (AXR2: TAS0, AXR3: TAS1)
   * - 8-11
     - TAS0 ANC low-latency (AXR0)
     - Not used
   * - 12-15
     - TAS1 ANC low-latency (AXR0)
     - Not used

For the purpose of evaluation, the overlay routes both normal playback and ANC
low-latency playback to different TDM slots on the same AXR0 pin. To use ANC
low-latency playback, enable the low-latency playback (LLP) mode and the
``ANC Path`` switch with :command:`amixer`.

Audio card topology
===================

The card is an ``audio-graph-card2`` DPCM sound card. One front-end playback
stream on McASP1 fans out to the audio and ANC back-end DAIs of both
amplifiers, and the feedback back-end DAIs of both amplifiers fan in to one
front-end capture stream. The overlay source and a description of each node are
in the DPCM example under :ref:`DPCM topology <mcasp-dpcm-topology>`.
