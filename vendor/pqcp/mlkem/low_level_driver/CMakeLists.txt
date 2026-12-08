#-------------------------------------------------------------------------------
# SPDX-FileCopyrightText: Copyright The TrustedFirmware-M Contributors
#
# SPDX-License-Identifier: BSD-3-Clause
#
#-------------------------------------------------------------------------------

add_library(${PQCP_MLKEM_TARGET_NAME} STATIC)

# One translation unit builds ML-KEM-512, -768 and -1024 from mlkem-native.
target_sources(${PQCP_MLKEM_TARGET_NAME}
    PRIVATE
        src/pqcp_mlkem_native.c
)

target_include_directories(${PQCP_MLKEM_TARGET_NAME}
    PUBLIC
        include
        ${MLKEM_NATIVE_PATH}/mlkem
)
