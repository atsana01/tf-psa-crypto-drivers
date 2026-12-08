##############################
PQCP ML-KEM transparent driver
##############################

..
   SPDX-FileCopyrightText: Copyright The TrustedFirmware-M Contributors

   SPDX-License-Identifier: BSD-3-Clause

A transparent PSA Crypto driver for ML-KEM (FIPS 203), backed by
`mlkem-native <https://github.com/pq-code-package/mlkem-native>`_. It covers
ML-KEM-512, ML-KEM-768 and ML-KEM-1024 with the identifiers of the PSA
Certified Crypto API 1.4 PQC Extension (``PSA_KEY_TYPE_ML_KEM_KEY_PAIR``,
``PSA_KEY_TYPE_ML_KEM_PUBLIC_KEY``, ``PSA_ALG_ML_KEM``).

Layout
======

- ``low_level_driver``: one translation unit that builds the three parameter
  sets from mlkem-native (multi-level build, namespace ``pqcp_psa_mlkem``).
  The randomized mlkem-native API is compiled out; all randomness comes from
  ``psa_generate_random()``.
- ``psa_driver_api``: the PSA driver entry points with prefix
  ``pqcp_mlkem_psa`` (generate, import, export, export public key, encapsulate,
  decapsulate). They depend only on the PSA Crypto headers and mlkem-native.

Key formats
===========

- Key pair: the 64-byte seed ``d || z``. The expanded keys are recomputed
  for each operation and wiped before returning, so no expanded
  decapsulation key is kept in a key slot. The cost is one key expansion per
  ``psa_decapsulate()`` and per encapsulation with a key-pair key.
- Public key: the encapsulation key (800, 1184 or 1568 bytes).

Dependencies
============

The driver needs a TF-PSA-Crypto core with the ML-KEM identifiers, the
``PSA_WANT_ALG_ML_KEM`` option, the key encapsulation size macros,
``psa_encapsulate()``/``psa_decapsulate()`` and dispatch to this driver.
That core support is not in TF-PSA-Crypto yet. The build fails with an
``#error`` when the identifiers are missing.

A driver configuration that enables it:

.. code-block:: c

   #define PSA_WANT_ALG_ML_KEM 1
   #define MBEDTLS_PSA_ACCEL_ALG_ML_KEM
   #define PSA_CRYPTO_DRIVER_PQCP_MLKEM

Building
========

Set ``MLKEM_NATIVE_PATH`` to an mlkem-native source tree and
``PQCP_MLKEM_PSA_INTERFACE`` to the target that provides the PSA Crypto
headers, then ``add_subdirectory()`` this directory. This creates
``pqcp_mlkem`` (low level) and ``pqcp_mlkem_psa_driver_api``, with an
optional ``PQCP_MLKEM_TARGET_PREFIX``.

Testing hook
============

``PQCP_MLKEM_PSA_TEST_HOOKS`` adds ``pqcp_mlkem_psa_test_set_coins()`` so
that ACVP encapsulation vectors can be replayed through the PSA API. It must
not be defined in production builds.
