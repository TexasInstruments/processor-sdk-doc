#################################
Low Power Mode Software Sequences
#################################

Overview
********

AM62Lx supports many low power modes (LPMs), including suspend-to-RAM and power off modes.
The :ref:`Low Power Modes<lpm_modes>` section describes these modes in more detail.

The following diagrams show the software sequence for suspending to and resuming
from each LPM. Each diagram starts when userspace requests suspend and ends
when the system has fully resumed.

Each diagram has four columns, one for each software component involved:

* **User**: Linux userspace.
* **Linux**: the Linux kernel, running on the A53 cores.
* **TF-A**: Arm Trusted Firmware (TF-A), running on the A53 cores.
* **TIFS Core**: Texas Instruments Foundational Security (TIFS), the secure
  firmware, running on its own dedicated core.

RTC Only
========

.. Image:: /images/am62l_lpm_rtc_only_sw_flow.png

.. _rtc_io_ddr_sw_diagram:

RTC + I/O + DDR
===============

.. Image:: /images/am62l_lpm_rtc_io_ddr_sw_flow.png

DeepSleep
=========

The following diagram assumes that the Linux path for entering DeepSleep is through
the ``deep`` path. The only part of the sequence that differs is the Linux path between
the ``deep`` and ``s2idle`` paths. For the ``s2idle`` Linux path sequence, refer to the
Linux column in :ref:`RTC + I/O + DDR software flow diagram<rtc_io_ddr_sw_diagram>`.

.. Image:: /images/am62l_lpm_deepsleep_sw_flow.png

