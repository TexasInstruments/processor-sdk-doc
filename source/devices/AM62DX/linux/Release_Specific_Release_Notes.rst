.. _Release-note-label:

#############
Release Notes
#############

Overview
========

The **Processor Software Development Kit (Processor SDK)** is a unified software platform for TI embedded processors
providing easy setup and fast out-of-the-box access to benchmarks and demos. All releases of Processor SDK are
consistent across TI's broad portfolio, allowing developers to seamlessly reuse and develop software across devices.
Developing a scalable platform solutions has never been easier than with the Processor SDK and TI's embedded processor
solutions.

To simplify the end user experience, Processor SDK Linux AM62Dx installer provides everything needed as discussed below
to create the embedded system from "scratch" :

-  Platform/board-support software and configuration files for Linux
-  U-Boot and Kernel sources and configuration files
-  An ARM cross-compiling toolchain as well as other host binaries and components
-  A Yocto/OE compliant filesystem and sources for example applications
-  A variety of scripts and Makefiles to automate certain tasks
-  Other components needed to build an embedded system that don't fit neatly into one of the above buckets
-  Reference Examples, benchmarks

This release supports High Security - Field Securable (HS-FS) devices. For migration guide and other info, refer :ref:`HS-Migration-Guide`

Release versioning scheme
=========================

Processor SDK releases follow the 5-duplet versioning scheme ``YY.RR.EE.CC.SS``, where:

- ``YY`` - Yearly baseline. Increments with each new LTS baseline.
- ``RR`` - Release index within the yearly baseline. Each yearly baseline includes many stable releases.
- ``EE`` - Extended release index within a stable baseline.
- ``CC`` - Release Candidate for common foundational BSP components such as Linux, U-Boot, ATF, OPTEE, Firmware and OE manifest including meta-ti, meta-arago.
- ``SS`` - SDK Release identifier for Distro layers (Yocto meta-tisdk, meta-edgeai) with OOB Demos and Installers.

Licensing
=========

Please refer to the software manifests, which outlines the licensing
status for all packages included in this release. The manifest can be
found on the SDK download page or in the installed directory as indicated below.

-  Linux Manifest:  :file:`<PSDK_PATH>/manifest/software_manifest.htm`

Software Bill of Materials (SBOM)
=================================

|__SDK_FULL_NAME__| releases include Software Bill of Materials (SBOM) files in SPDX 3.0
format for Yocto. SBOM for released artifacts be found on the |__SDK_DOWNLOAD_URL__|.
For more refer :ref:`Working with SBOM <how-to-work-with-sbom>`.

Release 12.02.00.07.05
======================

Released on December 2026

What's new
----------

**Processor SDK Linux AM62DX Release has following new features:**

  - Yocto Wrynose baseline integration including RT-linux, expanding platform support to the latest Yocto LTS cycle.
  - Streamlined Yocto build workflow for :file:`tisdk-edgeai-image`: simplifying the SDK compilation process - refer :ref:`Building the SDK with Yocto <building-the-sdk-with-yocto>`
  - EdgeAI C7x™ DSP firmware (:file:`dsp_edgeai_c7x_1_release_strip.out`) with dedicated memory carveout pre-configured for audio AI inference workloads, enabling seamless offload of model execution to the C7x™ DSP.
  - Support for deploying custom inference models and signal processing algorithms on the C7x™ DSP, via the `Bring Your Own Model (BYOM) <https://software-dl.ti.com/processor-sdk-linux/esd/AM62DX/12_02_00_07_05/exports/docs/devices/AM62DX/edgeai/integrating_new_model.html>`__ for Audio AI and C7x™ DSP.
  - Ready-to-use examples demonstrating GCRN-based speech enhancement and YAMNet-based sound event classification using `C++ inference application <https://software-dl.ti.com/processor-sdk-linux/esd/AM62DX/12_02_00_07_05/exports/docs/devices/AM62DX/edgeai/linux_audio_inference_app.html>`__ and `GStreamer pipelines <https://software-dl.ti.com/processor-sdk-linux/esd/AM62DX/12_02_00_07_05/exports/docs/devices/AM62DX/edgeai/getting_started_gstreamer.html>`__.
  - PipeWire audio routing and mixing: Route and mix audio streams across Linux applications and audio devices for simultaneous playback and recording.
  - Second 2026 LTS Reference Release Including RT combined branch model
  - Important Bug Fixes on top of Processor SDK 12.00.00.07.04 Release.
  - :ref:`AI-assisted development <ti-agentic-skills>`: explore SDK documentation, configure software, and debug workflows using AI coding assistants.
  - Review Issue Tracker Section for the new fixes.

What's included
---------------

**Key Release References:**

  - `Out-of-Box Web GUI Demo <https://software-dl.ti.com/processor-sdk-linux/esd/AM62DX/12_02_00_07_05/exports/docs/devices/AM62DX/edgeai/out_of_box_demo.html>`__ for running audio AI directly from a browser
  - Bring Your Own Model (BYOM) support for `integrating custom deep learning models <https://software-dl.ti.com/processor-sdk-linux/esd/AM62DX/12_02_00_07_05/exports/docs/devices/AM62DX/edgeai/integrating_new_model.html>`__
  - `C++ Inference Application <https://software-dl.ti.com/processor-sdk-linux/esd/AM62DX/12_02_00_07_05/exports/docs/devices/AM62DX/edgeai/linux_audio_inference_app.html>`__ for audio AI pipelines
  - `GStreamer Audio Pipelines <https://software-dl.ti.com/processor-sdk-linux/esd/AM62DX/12_02_00_07_05/exports/docs/devices/AM62DX/edgeai/getting_started_gstreamer.html>`__ development for speech enhancement and audio classification
  - `Edgeai performance benchmarking <https://software-dl.ti.com/processor-sdk-linux/esd/AM62DX/12_02_00_07_05/exports/docs/devices/AM62DX/edgeai/performance.html>`__ for audio AI workloads
  - `EdgeAI Model Zoo <https://software-dl.ti.com/processor-sdk-linux/esd/AM62DX/12_02_00_07_05/exports/docs/devices/AM62DX/edgeai/model_zoo.html>`__ with pre-trained, pre-compiled models for audio AI
  - `Model Compile and Evaluate <https://software-dl.ti.com/processor-sdk-linux/esd/AM62DX/12_02_00_07_05/exports/docs/devices/AM62DX/edgeai/model_compile_evaluate.html>`__ workflow for custom models
  - `Model Inspector <https://software-dl.ti.com/processor-sdk-linux/esd/AM62DX/12_02_00_07_05/exports/docs/devices/AM62DX/edgeai/model_inspector.html>`__ for visualizing C7x™ DSP offload and model structure
  - Signal Chain OOB example :ref:`Cascade Biquad Parametric EQ Demo <AM62D-cascade-biquad-parametric-eq-from-linux-user-guide>`
  - 8-channel recording support :ref:`Audio User Guide <Audio_User_Guide>`
  - Security: Post Quantum Cryptography using Module Lattice (ML) Key Encapsulation Mechanism (KEM) or ML-KEM, ML Digital Signature Algorithm (DSA) or ML-DSA, and Stateless Hash-Based (SLH) DSA or SLH-DSA - :ref:`Post Quantum Cryptography <post_quantum_cryptography>`
  - Snagfactory Support - :ref:`Snagfactory Tool <Flash-via-Fastboot>`
  - LPM support :ref:`Power-Management <Power-Management>`
  - TAS67CD-AEC audio daughter card support in :ref:`DPCM mode <mcasp-dpcm-topology>`, see :ref:`TAS67CD-AEC daughter card setup <tas67cd-aec-daughter-card>`
  - CDCE6214 external clock support, providing a 48 kHz-derived clock source to McASP for audio

**Component version:**

  - Kernel 6.18.63
  - U-Boot 2026.01
  - Toolchain GCC 15.3
  - ATF 2.15
  - OPTEE 4.11.0
  - TIFS Firmware `v12.02.02 <https://software-dl.ti.com/tisci/esd/12_02_02/release_notes/release_notes.html>`__ (Click on the link for more information)
  - Yocto Wrynose
  - IPC Firmware REL.MCUSDK.K3.12.02.00.13
  - PCM6240 ADC Firmware 1.0.0.0
  - DM Firmware 12.02.00.08

.. _release-specific-build-information:

Build Information
=================

Arago (Yocto/OE)
----------------

.. list-table::
   :header-rows: 1
   :widths: 15, 30, 30, 30

   * - Component
     - Branch Info
     - Tag Info
     - Config Info
   * - U-Boot
     - `ti-u-boot-2026.01 <https://git.ti.com/cgit/ti-u-boot/ti-u-boot/log/?h=ti-u-boot-2026.01>`__
     - `12.02.00.07 <https://git.ti.com/cgit/ti-u-boot/ti-u-boot/tag/?h=12.02.00.07>`__
     - :ref:`Build Config <Build-U-Boot-label>`
   * - TF-A
     - `master <https://git.trustedfirmware.org/plugins/gitiles/TF-A/trusted-firmware-a.git/+/refs/heads/master>`__
     - `v2.15 <https://git.yoctoproject.org/meta-ti/tree/meta-ti-bsp/recipes-bsp/trusted-firmware-a/trusted-firmware-a-ti.inc?h=12.02.00.07#n5>`__
     -
   * - OPTEE
     - `master <https://github.com/OP-TEE/optee_os/tree/master>`__
     - `4.11.0 <https://git.yoctoproject.org/meta-ti/tree/meta-ti-bsp/recipes-security/optee/optee-os-ti-version.inc?h=12.02.00.07#n1>`__
     - |__OPTEE_PLATFORM_FLAVOR__|
   * - Linux Firmware
     - `ti-linux-firmware <https://git.ti.com/cgit/processor-firmware/ti-linux-firmware/log/?h=ti-linux-firmware>`__
     - `12.02.00.07 <https://git.ti.com/cgit/processor-firmware/ti-linux-firmware/tag/?h=12.02.00.07>`__
     -
   * - Linux Kernel
     - `ti-linux-6.18.y <https://git.ti.com/cgit/ti-linux-kernel/ti-linux-kernel/log/?h=ti-linux-6.18.y>`__
     - `12.02.00.07 <https://git.ti.com/cgit/ti-linux-kernel/ti-linux-kernel/tag/?h=12.02.00.07>`__
     - `non-RT <https://git.yoctoproject.org/meta-ti/tree/meta-ti-bsp/recipes-kernel/linux/linux-ti-staging-6.18/k3/defconfig?h=12.02.00.07>`__ , `RT <https://git.yoctoproject.org/meta-ti/tree/meta-ti-bsp/recipes-kernel/linux/linux-ti-staging-rt-6.18/k3/defconfig?h=12.02.00.07>`__
   * - meta-ti
     - `wrynose <https://git.yoctoproject.org/meta-ti/log/?h=wrynose>`__
     - `12.02.00.07 <https://git.yoctoproject.org/meta-ti/tag/?h=12.02.00.07>`__
     - |__SDK_BUILD_MACHINE__|
   * - meta-arago
     - `wrynose <https://git.yoctoproject.org/meta-arago/log/?h=wrynose>`__
     - `12.02.00.07 <https://git.yoctoproject.org/meta-arago/tag/?h=12.02.00.07>`__
     -
   * - meta-tisdk
     - `wrynose <https://git.ti.com/cgit/ti-sdk-linux/meta-tisdk/log/?h=wrynose>`__
     - `12.02.00.07.05 <https://git.ti.com/cgit/ti-sdk-linux/meta-tisdk/tag/?h=12.02.00.07.05>`__
     -
   * - meta-edgeai
     - `wrynose <https://git.ti.com/cgit/edgeai/meta-edgeai/log/?h=wrynose>`__
     - `12.02.00.07.05 <https://git.ti.com/cgit/edgeai/meta-edgeai/tag/?h=12.02.00.07.05>`__
     -

Issues Tracker
==============

.. note::

    - Release Specific Issues including details will be published through Software Incident Report (SIR) portal

    - Further Information can be found at `SIR Portal <https://sir.ext.ti.com/>`_

Errata Resolved
---------------
.. csv-table::
   :header: "Record ID", "Title"
   :widths: 15, 70

   "`EXT_EP-13303 <https://sir.ext.ti.com/jira/browse/EXT_EP-13303>`_","Kernel: MMCSD HS200 Write Failures"

Errata Open
-----------
.. csv-table::
   :header: "Record ID", "Title"
   :widths: 15, 70

   "`EXT_EP-13304 <https://sir.ext.ti.com/jira/browse/EXT_EP-13304>`_","U-Boot: MMCSD HS200 Write Failures"

Issues Resolved
---------------
.. csv-table::
   :header: "Record ID", "Title"
   :widths: 15, 70

   "`EXT_EP-13321 <https://sir.ext.ti.com/jira/browse/EXT_EP-13321>`_","gstreamer 1.26.9: v4l2src format negotiation fails with capsfilter constraints"
   "`EXT_EP-13318 <https://sir.ext.ti.com/jira/browse/EXT_EP-13318>`_","AM62D: audio driver suspend and resume is failing"
   "`EXT_EP-13314 <https://sir.ext.ti.com/jira/browse/EXT_EP-13314>`_","AM62Lx Linux SDK documentation on CPSW XDP points to PRU-ICSSG XDP"

Issues Open
-----------
.. csv-table::
   :header: "Record ID", "Title"
   :widths: 15, 70

   "`EXT_SITMPUSW-328 <https://sir.ext.ti.com/jira/browse/EXT_SITMPUSW-328>`_","Jailhouse references to be removed from AM62D Linux SDK documentation"
