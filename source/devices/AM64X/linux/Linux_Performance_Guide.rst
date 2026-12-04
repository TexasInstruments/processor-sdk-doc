#################################
 Linux 12.02.00 Performance Guide
#################################

***************
Read This First
***************

**All performance numbers provided in this document are gathered using
following Evaluation Modules unless otherwise specified.**

+----------------+----------------------------------------------------------------------------------------------------------------+
| Name           | Description                                                                                                    |
+================+================================================================================================================+
| AM64x EVM      |  AM64x Evaluation Module rev E1 with ARM running at 1GHz, DDR data rate 1600 MT/S                              |
+----------------+----------------------------------------------------------------------------------------------------------------+

Table:  Evaluation Modules

*****************
About This Manual
*****************

This document provides performance data for each of the device drivers
which are part of the Processor SDK Linux package. This document should be
used in conjunction with release notes and user guides provided with the
Processor SDK Linux package for information on specific issues present
with drivers included in a particular release.

For further information or to report any problems, contact
https://e2e.ti.com/ or https://support.ti.com/

|

*****************
System Benchmarks
*****************

|

|

CRYPTO
======

.. _crypto-performance:

Crypto Performance Comparison
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

The following table shows different AES/SHA algorithms throughput measured using
openssl speed across the SA2UL accelerator, ARM Cryptographic Extension (CE), and baseline ARM CPU.

.. csv-table:: Crypto Accelerator Performance
   :header: "Algorithm", "Size (bytes)", "Accelerator (MB/s)", "ARM CE (MB/s)", "ARM (MB/s)"
   :widths: 20, 25, 20, 20, 20

   "aes-128-cbc", "16 bytes", "0.36", "68.08", "21.91"
   "aes-128-cbc", "64 bytes", "1.59", "211.98", "27.78"
   "aes-128-cbc", "256 bytes", "6.32", "443.63", "29.93"
   "aes-128-cbc", "1024 bytes", "20.56", "623.45", "30.53"
   "aes-128-cbc", "8192 bytes", "74.43", "709.73", "30.69"
   "aes-128-cbc", "16384 bytes", "110.54", "716.33", "30.70"
   "aes-128-ecb", "16 bytes", "0.36", "72.75", "23.13"
   "aes-128-ecb", "64 bytes", "1.62", "178.09", "28.65"
   "aes-128-ecb", "256 bytes", "6.50", "419.86", "30.61"
   "aes-128-ecb", "1024 bytes", "21.62", "685.03", "31.13"
   "aes-128-ecb", "8192 bytes", "103.51", "805.67", "31.28"
   "aes-128-ecb", "16384 bytes", "142.16", "815.49", "31.28"
   "aes-192-cbc", "16 bytes", "0.35", "65.28", "19.52"
   "aes-192-cbc", "64 bytes", "1.56", "172.61", "24.04"
   "aes-192-cbc", "256 bytes", "6.22", "330.79", "25.64"
   "aes-192-cbc", "1024 bytes", "20.71", "483.88", "26.08"
   "aes-192-cbc", "8192 bytes", "95.35", "534.93", "26.20"
   "aes-192-cbc", "16384 bytes", "127.43", "538.64", "26.18"
   "aes-192-ecb", "16 bytes", "0.36", "67.98", "20.28"
   "aes-192-ecb", "64 bytes", "1.63", "185.15", "24.66"
   "aes-192-ecb", "256 bytes", "6.42", "411.59", "26.12"
   "aes-192-ecb", "1024 bytes", "21.09", "497.38", "26.51"
   "aes-192-ecb", "8192 bytes", "99.30", "605.71", "26.63"
   "aes-192-ecb", "16384 bytes", "131.57", "695.54", "26.63"
   "aes-256-cbc", "16 bytes", "0.35", "63.61", "17.48"
   "aes-256-cbc", "64 bytes", "1.61", "160.61", "21.15"
   "aes-256-cbc", "256 bytes", "6.33", "272.47", "22.38"
   "aes-256-cbc", "1024 bytes", "20.67", "396.96", "22.75"
   "aes-256-cbc", "8192 bytes", "92.03", "441.80", "22.85"
   "aes-256-cbc", "16384 bytes", "119.35", "444.41", "22.84"
   "aes-256-ecb", "16 bytes", "0.37", "67.26", "18.35"
   "aes-256-ecb", "64 bytes", "1.63", "178.46", "21.72"
   "aes-256-ecb", "256 bytes", "6.48", "373.80", "22.79"
   "aes-256-ecb", "1024 bytes", "21.39", "460.67", "23.07"
   "aes-256-ecb", "8192 bytes", "95.96", "525.96", "23.16"
   "aes-256-ecb", "16384 bytes", "126.52", "608.57", "23.15"
   "sha2-256", "16 bytes", "0.36", "8.77", "5.64"
   "sha2-256", "64 bytes", "1.42", "30.33", "16.38"
   "sha2-256", "256 bytes", "5.66", "107.92", "36.64"
   "sha2-256", "1024 bytes", "21.65", "246.40", "53.18"
   "sha2-256", "8192 bytes", "123.66", "387.46", "61.28"
   "sha2-256", "16384 bytes", "187.98", "403.68", "61.89"
   "sha2-512", "16 bytes", "0.35", "5.36", "5.37"
   "sha2-512", "64 bytes", "1.39", "17.74", "21.29"
   "sha2-512", "256 bytes", "5.26", "44.40", "45.89"
   "sha2-512", "1024 bytes", "18.11", "76.43", "76.51"
   "sha2-512", "8192 bytes", "61.89", "95.00", "94.99"
   "sha2-512", "16384 bytes", "74.92", "96.63", "96.66"

.. csv-table:: CPU Usage %
   :header: "Algorithm", "Accelerator (%)", "ARM CE (%)", "ARM (%)"
   :widths: 25, 25, 25, 25

   "aes-128-cbc", "36%", "99%", "99%"
   "aes-128-ecb", "39%", "96%", "99%"
   "aes-192-cbc", "38%", "96%", "99%"
   "aes-192-ecb", "39%", "94%", "99%"
   "aes-256-cbc", "38%", "95%", "99%"
   "aes-256-ecb", "38%", "95%", "99%"
   "sha2-256", "93%", "96%", "99%"
   "sha2-512", "93%", "96%", "99%"
