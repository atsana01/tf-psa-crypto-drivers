#-------------------------------------------------------------------------------
# SPDX-FileCopyrightText: Copyright The TrustedFirmware-M Contributors
#
# SPDX-License-Identifier: BSD-3-Clause
#
#-------------------------------------------------------------------------------

# ML-KEM (FIPS 203) transparent driver backed by mlkem-native.
#
# MLKEM_NATIVE_PATH must point to an mlkem-native source tree (the directory
# that contains mlkem/). The PSA layer needs a TF-PSA-Crypto with the ML-KEM
# identifiers and psa_encapsulate()/psa_decapsulate(); pass its interface
# target in PQCP_MLKEM_PSA_INTERFACE.

set(PQCP_MLKEM_TARGET_NAME ${PQCP_MLKEM_TARGET_PREFIX}pqcp_mlkem)

if (NOT DEFINED MLKEM_NATIVE_PATH)
    message(FATAL_ERROR "When building pqcp_mlkem, MLKEM_NATIVE_PATH must be specified")
endif()

add_subdirectory(low_level_driver)
add_subdirectory(psa_driver_api)
