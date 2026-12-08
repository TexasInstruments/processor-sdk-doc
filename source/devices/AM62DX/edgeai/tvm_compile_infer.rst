.. include:: <isonum.txt>

.. _edgeai_tvm_compile_infer:

########################################
TVM based Compiler and Runtime Framework
########################################

**TI TVM** is the compiler and runtime for the |__PART_FAMILY_NAME__| audio
models. It compiles an ONNX model on an x86 host into a deployable artifact and
runs that artifact on the C7\ |trade| NPU, on the host (PC emulation) or on the
EVM. The only requirements are the TI TVM Python wheel and two cross-compilers.

For how TVM and TIDL split a model between the MMA and the C7x\ |trade| DSP, and the
compile-and-deploy stages, see the overview in
:ref:`EdgeAI Model Workflow <edgeai-tvm-tidl>`.

This page gives the shortest path from a model to a running inference. The
complete reference - compile options, calibration, the ``tvmc`` CLI, the C++
runtime API, supported operators, and troubleshooting - is in the |__TVM_DOCS__|.

.. note::

   To measure accuracy over a data set or benchmark several models, see
   :ref:`edgeai-tidlrunner <edgeai_tidlrunner>`. It uses TI TVM for compilation
   and inference and produces the same artifacts.

*****
Setup
*****

Compilation runs on an x86 host (Ubuntu 22.04, Python 3.10, at least 16 GB RAM
and 20 GB free disk). Inference runs on the host or on the EVM, which needs no
extra installation because the SDK image already contains the TVM runtime.

#. **Install the TI TVM wheel** (|__TVM_VERSION__|) in a Python 3.10 virtual environment:

   .. parsed-literal::

      $ pip3 install |__TVM_WHEEL_URL__|

   Verify it with ``python3 -c "import tvm; print(tvm.__version__)"``.

#. **Install the cross-compilers.** The out-of-box example is packaged inside the
   wheel. Its setup script downloads the C7000 CGT and ARM GCC toolchains:

   .. code-block:: console

      $ cd $(python3 -c "import os, tvm; print(os.path.dirname(tvm.__file__))")/ti_example/
      $ pip install -r requirements.txt
      $ ./setup_deps.sh

#. **Set the target device** in every new shell:

   .. code-block:: console

      $ export SOC=am62d

.. _edgeai-tvm-compile:

*******
Compile
*******

Compilation imports the ONNX graph, offloads TIDL-supported layers to the
C7\ |trade| NPU, and generates C7\ |trade| code for the rest. The model is
compiled twice, first for the x86 host and then for the AArch64 EVM, and the TIDL
results are reused for the second build. The output is always three files:
:file:`deploy_lib.so`, :file:`deploy_graph.json` and :file:`deploy_param.params`.

The out-of-box example compiles YAMNet in one command:

.. code-block:: console

   $ python3 tvm_example.py --compile --models yamnet --target evm

Use ``--target pc`` for host emulation only. The artifacts are written to
:file:`model-artifacts/yamnet/artifacts/`.

To compile your own model, follow the |__TVM_BYOM__| guide in the |__TVM_DOCS__|. It
covers verifying the model, preparing calibration data that matches your real
inputs, and compiling with the ``compile_model`` Python API or the ``tvmc`` CLI.
Both produce identical artifacts.

.. _edgeai-tvm-infer:

*****
Infer
*****

Run the compiled artifacts to check outputs before integrating them into an
application.

- **Python** - the TVM ``graph_executor``. The out-of-box example wraps it:

  .. code-block:: console

     $ python3 tvm_example.py --infer --models yamnet

  Run this from the :file:`ti_example/` directory on the EVM after copying or
  NFS-mounting it from the host. On x86, ``LD_LIBRARY_PATH`` must include the
  TIDL tools path.

- **C++** - the TVM C++ runtime API, for deployment without Python. This is what
  the Linux application uses. The example under :file:`ti_example/cpp/` builds
  with ``./build.sh``.

.. note::

   The first inference on the EVM includes TIDL initialization overhead. Run a
   warm-up inference before measuring performance.

The ``tvm-model-daemon`` and ``tvm-model-preload`` services exist only to run
the Processor SDK out-of-box demos, and the SDK enables them by default. They can
interfere with your own TVM inference, so keep them disabled unless you are
running those demos. Stop and disable them on the EVM before running inference:

.. code-block:: console

   $ # Stop the services now, then keep them disabled across reboots
   $ systemctl stop tvm-model-daemon tvm-model-preload
   $ systemctl disable tvm-model-daemon tvm-model-preload

To run the SDK out-of-box demos again, start the services and keep them enabled
across reboots:

.. code-block:: console

   $ systemctl restart tvm-model-daemon tvm-model-preload
   $ systemctl enable tvm-model-daemon tvm-model-preload

**********
Next steps
**********

- Wire the artifacts into the Linux application or GStreamer:
  :ref:`Integrating a New Model into SDK Pipelines <am62dx_edgeai_integrating_new_model>`.
