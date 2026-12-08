.. include:: <isonum.txt>

.. _edgeai-introduction:

#####################
EdgeAI Model Workflow
#####################

.. _edgeai-tvm-tidl:

****************************************
TVM based Compiler and Runtime Framework
****************************************

The AM62D audio models compile and deploy with **TI TVM**. This is TI's fork
of the `Apache TVM <https://tvm.apache.org/>`__ deep-learning compiler. The
target accelerator is the **C7**\ |trade| **NPU** - TI's Neural Processing
Unit. It combines the **C7x DSP** with the **Matrix Multiplication
Accelerator (MMA)**.

TI TVM adds **TIDL** (TI Deep Learning) as an accelerator backend. TIDL
offloads supported layers to the MMA. TVM generates **C7x DSP** code for any
layers that are left. The MMA and the C7x DSP together form the C7\ |trade|
NPU. The result is one deployable artifact. The **entire model runs on the
C7**\ |trade| **NPU**.

Compilation runs on an x86 host in three stages:

#. **Model import** - TVM imports the ONNX graph.
#. **Partitioning** - the TIDL import API splits the graph into TIDL-supported
   subgraphs and the rest. The TIDL network compiler builds the subgraphs. TVM
   generates C7x DSP code for the rest.
#. **Artifact generation** - TVM packages both parts into one TVM-RT
   deployable artifact (:file:`deploy_lib.so` + :file:`deploy_graph.json` +
   :file:`deploy_param.params`).

At run time, the AM62D TVM runtime loads this artifact. It then sends the
offloaded subgraphs to TIDL-RT on the C7\ |trade| NPU.

.. figure:: /images/audioai/tvm_tidl_flow.svg
   :width: 80 %
   :align: center

   TVM + TIDL compile-and-deploy flow. Green blocks are handled by TIDL; white
   blocks are handled by TVM.

****************
Quick references
****************

The table below lists the tasks that come up at different development stages:
running the TI pre-compiled models on the EVM, compiling a model, running
inference, benchmarking, and deploying a model in the SDK pipelines.
Refer to the links below for detailed guidance on each task.

.. list-table::
   :header-rows: 1
   :widths: 40 60

   * - Task
     - Reference links
   * - Run pre-compiled reference models on the EVM
     - :ref:`EdgeAI Model Zoo <edgeai_model_zoo>`
   * - Compile and run a model with the TVM wheel
     - :ref:`TVM based Compiler and Runtime Framework <edgeai_tvm_compile_infer>`
   * - Evaluate accuracy over a data set, or run compile, infer and evaluate
       from a YAML config for one or many models
     - :ref:`Evaluation and Benchmarking Toolkit - edgeai-tidlrunner <edgeai_tidlrunner>`
   * - Inspect a compiled model in an interactive HTML report
     - :ref:`Model Inspector <edgeai_model_inspector>`
   * - Deploy a compiled model in the Linux application or GStreamer
     - :ref:`Integrating a New Model into SDK Pipelines <am62dx_edgeai_integrating_new_model>`
