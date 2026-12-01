.. _am62dx_linux_audio_inference_app:

#########################
C++ Inference Application
#########################

************
Introduction
************

The AM62DX audio inference application (``rpmsg_inference_example``) is a C++ application
for running configurable audio and tensor pipelines across Linux and the C7x™ DSP. It is part
of the `rpmsg-dma <https://github.com/TexasInstruments/rpmsg-dma>`__ repository. The
application enables:

- **Real-time Audio Processing** — Process live input or WAV file inputs
- **DSP Offload** — Offload signal chains (ex: STFT, ISTFT and deinterleave/interleave) to the C7x™ DSP over RPMsg-DMA
- **TVM Inference** — Run TVM-compiled deep learning models on the C7x™ NPU
- **Flexible I/O** — WAV files, live ALSA capture, raw PCM streams, or binary tensors
- **JSON Pipeline Configuration** — Define processing chains via JSON files
- **Model Daemon Mode** — A model daemon hot-reloads artifacts without an application rebuild

*******************
Supported Pipelines
*******************

.. list-table::
   :header-rows: 1
   :widths: 30 30 20 20

   * - Pipeline
     - JSON file
     - Default input
     - Output
   * - Speech enhancement (GCRN)
     - :file:`pipeline_speech_enhancement.json`
     - :file:`input_audio.wav`
     - Enhanced WAV file
   * - Audio classification (YAMNet)
     - :file:`pipeline_audio_classification_yamnet.json`
     - :file:`speech_whistling2.wav`
     - Top-k class names and scores
   * - Audio classification (VGGish)
     - :file:`pipeline_audio_classification_vggish.json`
     - :file:`urbansound_16k.wav`
     - Top-k class names and scores

*************
Prerequisites
*************

All runtime libraries, model artifacts, sample audio files, model daemon, and DSP firmware
verification are pre-packaged in the AM62DX EdgeAI image. See
:ref:`Models, Artifacts and Setup <am62dx_edgeai_models_artifacts_and_setup>` for details.

To build the application from source, the following host tools are required:

.. list-table::
   :header-rows: 1
   :widths: 30 70

   * - Tool
     - Purpose
   * - ARM Clang Toolchain
     - From Processor SDK Linux devkit; for cross-compilation
   * - CMake 3.10 or higher
     - Build system
   * - ``make``, ``git``
     - Build utilities
   * - Apache TVM headers (``TVM_ROOT``)
     - Paths/headers required for TVM-based compilation

*********************************
Compilation and Deployment on EVM
*********************************

The application is pre-installed on the AM62DX EdgeAI image. If you need to rebuild it
natively on the AM62D EVM, follow these steps:

Steps to compile on EVM
=======================

Clone the source repository and build:

.. code-block:: console

   root@am62dxx-evm:~# git clone https://github.com/TexasInstruments/rpmsg-dma.git -b main
   root@am62dxx-evm:~# cd rpmsg-dma

The example is under :file:`example/edge-ai/` and contains:

.. code-block:: text

   example/edge-ai/
   ├── CMakeLists.txt
   ├── src/                  application source files
   ├── include/              header files
   ├── json_files/           pipeline JSON configurations
   ├── labels/               classification label files
   ├── input_audio/          sample WAV input files
   ├── tvm-model-daemon.service
   └── tvm-model-preload.service

Configure and build only the Edge AI example:

.. code-block:: console

   root@am62dxx-evm:~/rpmsg-dma# cmake -S . -B build -DBUILD_EDGE_AI_EXAMPLE=ON \
                      -DBUILD_AUDIO_OFFLOAD_EXAMPLE=OFF \
                      -DBUILD_2DFFT_OFFLOAD_EXAMPLE=OFF \
                      -DBUILD_SIGNAL_CHAIN_BIQUAD_EXAMPLE=OFF
   root@am62dxx-evm:~/rpmsg-dma# cmake --build build

Steps to deploy on EVM
======================

Install the built binaries, firmware, configuration files, and assets to their system locations:

.. code-block:: console

   root@am62dxx-evm:~/rpmsg-dma# cmake --install build

This installs:

- Binaries (:file:`rpmsg_inference_example`, :file:`tvm_model_daemon`) to :file:`/usr/bin/`
- C7x firmware to :file:`/usr/lib/firmware/`
- Edge AI JSON pipeline configurations to :file:`/usr/share/tvm_inference/json/`
- Classification label files to :file:`/usr/share/tvm_inference/labels/`
- Sample audio inputs to :file:`/usr/share/tvm_inference/input/`
- Systemd service files (:file:`tvm-model-daemon.service`, :file:`tvm-model-preload.service`) to the system unit directory

.. note::

   Model artifacts referenced by the JSON files must be deployed separately to :file:`/usr/share/tvm_inference/artifacts/<model>/`.

**********************************
Compilation and Deployment on Host
**********************************

Cross-compile the application on a Linux development host, then deploy the binaries to the
AM62D EVM over the network or via SD card.

Steps to compile on Host
========================

#. Clone the source repository:

   .. code-block:: console

      host# git clone https://github.com/TexasInstruments/rpmsg-dma.git -b main
      host# cd rpmsg-dma

#. Download and install the AM62DX Linux SDK from |__SDK_DOWNLOAD_URL__|.
   Extract the SDK tarball and run the installation program on your development host.

#. Prepare the environment for cross compilation:

   .. code-block:: console

      host# source <path to linux installer>/linux-devkit/environment-setup

#. Set the Neo-TVM path:

   .. code-block:: console

      host# export NEO_TVM_PATH=/path/to/neo-tvm

#. Configure and build only the edge-ai example:

   .. code-block:: console

      [linux-devkit]:> cmake -S . -B build -DBUILD_EDGE_AI_EXAMPLE=ON \
                         -DBUILD_AUDIO_OFFLOAD_EXAMPLE=OFF \
                         -DBUILD_2DFFT_OFFLOAD_EXAMPLE=OFF \
                         -DBUILD_SIGNAL_CHAIN_BIQUAD_EXAMPLE=OFF
      [linux-devkit]:> cmake --build build

#. Install the built artifacts to a staging directory:

   .. code-block:: console

      [linux-devkit]:> cmake --install build --prefix /tmp/edgeai_install

   This prepares all binaries, firmware, JSON pipelines, labels, sample audio, and systemd services
   in a temporary staging area before deployment.

Steps to deploy on Host
=======================

Deploy the staged artifacts to the AM62D EVM using one of the following methods:

**Option 1: Network deployment (ssh/scp)**

For a minimal deployment (binaries only):

.. code-block:: console

   host# scp build/example/edge-ai/rpmsg_inference_example root@<EVM_IP>:/usr/bin/
   host# scp build/example/edge-ai/tvm_model_daemon root@<EVM_IP>:/usr/bin/

For a complete deployment including firmware, JSON pipelines, labels, sample audio, and systemd services:

.. code-block:: console

   host# cmake --install build --prefix /tmp/edgeai_install
   host# scp -r /tmp/edgeai_install/usr/bin/* root@<EVM_IP>:/usr/bin/
   host# scp -r /tmp/edgeai_install/usr/lib/firmware/* root@<EVM_IP>:/usr/lib/firmware/
   host# scp -r /tmp/edgeai_install/usr/share/tvm_inference/* root@<EVM_IP>:/usr/share/tvm_inference/
   host# scp /tmp/edgeai_install/usr/lib/systemd/system/tvm-model-daemon.service root@<EVM_IP>:/usr/lib/systemd/system/
   host# scp /tmp/edgeai_install/usr/lib/systemd/system/tvm-model-preload.service root@<EVM_IP>:/usr/lib/systemd/system/

**Option 2: SD card deployment**

Copy binaries directly to a mounted SD card

.. code-block:: console

   host# cp build/example/edge-ai/rpmsg_inference_example /mnt/rootfs/usr/bin/
   host# cp build/example/edge-ai/tvm_model_daemon /mnt/rootfs/usr/bin/

For a complete deployment to SD card:

.. code-block:: console

   host# cmake --install build --prefix /mnt/rootfs

Basic Syntax
============

.. code-block:: console

   rpmsg_inference_example <pipeline.json>                       # file input from JSON
   rpmsg_inference_example <pipeline.json> --device <alsa-dev>   # live ALSA capture
   rpmsg_inference_example <pipeline.json> --input-file <path>   # override input file
   rpmsg_inference_example <pipeline.json> --stream              # raw PCM from stdin
   rpmsg_inference_example <pipeline.json> --debug               # enable per-batch logs
   rpmsg_inference_example --preload                             # preload default model
   rpmsg_inference_example --version
   rpmsg_inference_example --help

*****************************
GCRN based Speech Enhancement
*****************************

Speech enhancement removes background noise from input audio source while keeping the speech
intelligible — useful for voice calls, meeting recordings, hearables, and any product
that captures speech in a noisy environment.

Speech Enhancement Pipeline using GCRN
======================================

Run with the default WAV file input:

.. code-block:: console

   am62dxx-evm:~# rpmsg_inference_example /usr/share/tvm_inference/json/pipeline_speech_enhancement.json
   edge-ai v0.0.4 (built Nov 20 2026 06:18:35)
   ===========================================
         RPMsg Inference Example
   ===========================================

   [App] Pipeline type: speech_enhancement
   [App] Description: GCRN 3-stage speech pipeline: STFT analyze -> TVM inference -> ISTFT synthesize
   [App] TVM artifacts configured: /usr/share/tvm_inference/artifacts/gcrn
   [App] Model changed (/usr/share/tvm_inference/artifacts/vggish/ -> /usr/share/tvm_inference/artifacts/gcrn), requesting daemon reload...
   [App] Daemon reloaded model: /usr/share/tvm_inference/artifacts/gcrn
   [App] Input configured: /usr/share/tvm_inference/input/input_audio.wav
   [App] Stages: 5
   [App] STFT parameters:  HOP=160 MODEL_ELEMS=322 BATCH_N=64 TOTAL_FRAMES=401
   [App] ISTFT parameters: HOP=160 MODEL_ELEMS=322 BATCH_N=64 TOTAL_FRAMES=401
   [App]   STFT spectral buffer: 516488 bytes
   [App]   ISTFT spectral buffer: 516488 bytes
   [App] Audio file info: 156302 samples, 16000Hz, 1 channel(s)
   [App] Loaded 156302 audio samples (9.76887 seconds)
   eptdev = rpmsg-char-8-6460
   Created endpt device rpmsg-char-8-6460, fd = 4 port = 1028
   [App] DMA buffers (reused across sequential stages):
   [App]   A (PCM / planar):  phys=0xc0600000 size=516488
   [App]   B (interleaved):   phys=0xc0680000 size=516488
   [App] Overlap-save chunking:
   [App]   TOTAL_FRAMES=401 OVERLAP_FRAMES=100 HOP_FRAMES=301 n_chunks=3
   [TVM] Connected to model daemon at /var/run/tvm-inference.sock
   [App] TVM initialized, input shape [1,2,401,161]
   [App] Chunk 1/3 [keep samples 0..56160] | STFT=11.0ms TVM=2322.8ms ISTFT=10.4ms total=2347.1ms
   [App] Chunk 2/3 [keep samples 8000..56160] | STFT=10.7ms TVM=2329.1ms ISTFT=9.3ms total=2351.6ms
   [App] Chunk 3/3 [keep samples 8000..59982] | STFT=10.7ms TVM=2319.4ms ISTFT=9.4ms total=2342.1ms
   [App] All chunks done | total=7041.3ms | 976 output frames (156302 samples)
   [App] Saving audio to: processed_output.wav
   [App] Output file info: 156302 samples, 16000Hz, 1 channel(s)
   [App] Successfully saved 156302 samples to processed_output.wav
   [App] Duration: 9.8 seconds
   [App] Saved to processed_output.wav
   PASSED
   [App] Application exited with code 0

******************************************
YAMNet & VGGish based Audio Classification
******************************************

Audio classification identifies *what* sound is present in input audio source — a siren,
glass breaking, a dog barking, a machine running. YAMNet recognizes 521 general sound
classes, while VGGish is a smaller 10-class model. Pick YAMNet for broad coverage, or
VGGish when you need a lighter model for a fixed set of sounds.

Audio Classification pipeline using YAMNet
==========================================

Run with the default WAV file input:

.. code-block:: console

   root@am62dxx-evm:~# rpmsg_inference_example /usr/share/tvm_inference/json/pipeline_audio_classification_yamnet.json
   edge-ai v0.0.4 (built Nov 20 2026 06:18:35)
   ===========================================
         RPMsg Inference Example
   ===========================================

   [App] Pipeline type: audio_classification
   [App] Description: YAMNet: speech -> STFT log-mel spectrogram -> TVM classification (521 classes)
   [App] TVM artifacts configured: /usr/share/tvm_inference/artifacts/yamnet
   [App] Model changed (/usr/share/tvm_inference/artifacts/gcrn -> /usr/share/tvm_inference/artifacts/yamnet), requesting daemon reload...

   [App] Daemon reloaded model: /usr/share/tvm_inference/artifacts/yamnet
   [App] Input configured: /usr/share/tvm_inference/input/speech_whistling2.wav
   [App] Stages: 2
   [App] STFT parameters: HOP=160 MODEL_ELEMS=64 BATCH_N=64 TOTAL_FRAMES=96
   [TVM] Connected to model daemon at /var/run/tvm-inference.sock
   [App] TVM initialized, input shape [1,1,96,64]
   [App] Loaded 521 class labels from /usr/share/tvm_inference/labels/yamnet_label_list.txt
   [App] Audio file info: 78720 samples, 16000Hz, 1 channel(s)
   [App] Loaded 78720 audio samples (4.92 seconds)
   eptdev = rpmsg-char-8-6627
   Created endpt device rpmsg-char-8-6627, fd = 5 port = 1028
   [App] DMA buffers:
   [App]   audio in: phys=0xc01b8000 size=20480
   [App]   mel out:  phys=0xc01d8000 size=24576
   [App] Total frames: 492 | Full chunks: 5
   [App] Chunk 1/5 STFT=16.3ms TVM=4.0ms total=20.3ms
   [App] Chunk 1 top-5:
   [App]   1. 4.6701  Speech
   [App]   2. -2.5945  Narration, monologue
   [App]   3. -3.1134  Conversation
   [App]   4. -3.6323  Speech synthesizer
   [App]   5. -4.6701  Inside, small room
   [App] Chunk 2/5 STFT=3.7ms TVM=3.8ms total=7.6ms
   [App] Chunk 2 top-5:
   [App]   1. -1.0378  Whistling
   [App]   2. -1.5567  Animal
   [App]   3. -2.0756  Bird
   [App]   4. -2.0756  Wild animals
   [App]   5. -2.0756  Domestic animals, pets
   [App] Chunk 3/5 STFT=3.7ms TVM=3.8ms total=7.5ms
   [App] Chunk 3 top-5:
   [App]   1. 3.1134  Whistling
   [App]   2. -2.5945  Whistle
   [App]   3. -3.1134  Alarm
   [App]   4. -5.7079  Inside, small room
   [App]   5. -6.2268  Bird
   [App] Chunk 4/5 STFT=3.7ms TVM=3.8ms total=7.5ms
   [App] Chunk 4 top-5:
   [App]   1. 0.0000  Whistling
   [App]   2. -1.0378  Whistle
   [App]   3. -1.0378  Alarm
   [App]   4. -6.2268  Inside, small room
   [App]   5. -6.7457  Water
   [App] Chunk 5/5 STFT=3.7ms TVM=3.8ms total=7.6ms
   [App] Chunk 5 top-5:
   [App]   1. 2.0756  Whistle
   [App]   2. 1.0378  Alarm
   [App]   3. 0.5189  Whistling
   [App]   4. -5.7079  Inside, small room
   [App]   5. -6.2268  Bird
   [App] Done: 492 mel frames | 5 TVM chunks | 51.1ms
   PASSED
   [App] Application exited with code 0


Live ALSA device input:

.. code-block:: console

   root@am62dxx-evm:~# rpmsg_inference_example \
     /usr/share/tvm_inference/json/pipeline_audio_classification_yamnet.json \
     --device plughw:0,0

Stream raw PCM from stdin (mono, S16_LE, 16 kHz):

.. code-block:: console

   root@am62dxx-evm:~# arecord -t raw -f S16_LE -c 1 -r 16000 | \
     rpmsg_inference_example \
       /usr/share/tvm_inference/json/pipeline_audio_classification_yamnet.json \
       --stream

Audio Classification Pipeline using VGGish
==========================================

Run with the default WAV file input:

.. code-block:: console

   root@am62dxx-evm:~# rpmsg_inference_example /usr/share/tvm_inference/json/pipeline_audio_classification_vggish.json
   edge-ai v0.0.4 (built Nov 20 2026 06:18:35)
   ===========================================
         RPMsg Inference Example
   ===========================================

   [App] Pipeline type: audio_classification
   [App] Description: VGGish: audio -> STFT log-mel spectrogram -> TVM classification (UrbanSound8K 10 classes)
   [App] TVM artifacts configured: /usr/share/tvm_inference/artifacts/vggish
   [App] Model changed (/usr/share/tvm_inference/artifacts/yamnet -> /usr/share/tvm_inference/artifacts/vggish), requesting daemon reload...
   [App] Daemon reloaded model: /usr/share/tvm_inference/artifacts/vggish
   [App] Input configured: /usr/share/tvm_inference/input/urbansound_16k.wav
   [App] Stages: 2
   [App] STFT parameters: HOP=512 MODEL_ELEMS=64 BATCH_N=64 TOTAL_FRAMES=126
   [TVM] Connected to model daemon at /var/run/tvm-inference.sock
   [App] TVM initialized, input shape [1,1,64,126]
   [App] Loaded 10 class labels from /usr/share/tvm_inference/labels/vggish_label_list.txt
   [App] Audio file info: 128000 samples, 16000Hz, 1 channel(s)
   [App] Loaded 128000 audio samples (8 seconds)
   eptdev = rpmsg-char-8-6734
   Created endpt device rpmsg-char-8-6734, fd = 5 port = 1028
   [App] DMA buffers:
   [App]   audio in: phys=0xc02b0000 size=65536
   [App]   mel out:  phys=0xc01b8000 size=32256
   [App] Total frames: 250 | Full chunks: 1
   [App] Chunk 1/1 STFT=31.9ms TVM=9.1ms total=41.0ms
   [App] Chunk 1 top-5:
   [App]   1. 14.9760  Street music
   [App]   2. 2.2567  Children playing
   [App]   3. -4.3082  Air conditioner
   [App]   4. -5.1288  Siren
   [App]   5. -5.9494  Car horn
   [App] Done: 250 mel frames | 1 TVM chunks | 41.1ms
   PASSED
   [App] Application exited with code 0
