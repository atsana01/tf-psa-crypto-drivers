#-------------------------------------------------------------------------------
# SPDX-FileCopyrightText: Copyright The TrustedFirmware-M Contributors
#
# SPDX-License-Identifier: BSD-3-Clause
#
#-------------------------------------------------------------------------------

set(PQCP_MLKEM_PSA_TARGET_NAME ${PQCP_MLKEM_TARGET_NAME}_psa_driver_api)

add_library(${PQCP_MLKEM_PSA_TARGET_NAME} STATIC EXCLUDE_FROM_ALL)

target_sources(${PQCP_MLKEM_PSA_TARGET_NAME}
    PRIVATE
        src/pqcp_mlkem_psa_driver.c
)

target_include_directories(${PQCP_MLKEM_PSA_TARGET_NAME}
    PUBLIC
        include
)

target_link_libraries(${PQCP_MLKEM_PSA_TARGET_NAME}
    PUBLIC
        ${PQCP_MLKEM_TARGET_NAME}
        ${PQCP_MLKEM_PSA_INTERFACE}
)
