# Generated Cmake Pico project file

cmake_minimum_required(VERSION 3.13)

set(CMAKE_C_STANDARD 11)
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

# Initialise pico_sdk from installed location
# (note this can come from environment, CMake cache etc)

# == DO NOT EDIT THE FOLLOWING LINES for the Raspberry Pi Pico VS Code Extension to work ==
if(WIN32)
    set(USERHOME $ENV{USERPROFILE})
else()
    set(USERHOME $ENV{HOME})
endif()
set(sdkVersion 2.3.1)
set(toolchainVersion 15_2_Rel1)
set(picotoolVersion 2.3.1)
set(picoVscode ${USERHOME}/.pico-sdk/cmake/pico-vscode.cmake)
if (EXISTS ${picoVscode})
    include(${picoVscode})
endif()
# ====================================================================================
option(PICOCALC_ROGUE_BLUETOOTH "Build picocalc-rogue-bt, with a Bluetooth keyboard (Pico 2 W)" OFF)
if (PICOCALC_ROGUE_BLUETOOTH)
    set(PICO_BOARD pico2_w CACHE STRING "Board type")
else()
    set(PICO_BOARD pico2 CACHE STRING "Board type")
endif()
# Not cached, so a change here reaches existing build directories;
# -DPICOCALC_ROGUE_VERSION=x.y still overrides it
if (NOT DEFINED PICOCALC_ROGUE_VERSION)
    set(PICOCALC_ROGUE_VERSION "1.3")
endif()
option(PICOCALC_ROGUE_NO_FLASH "Build a no_flash binary that runs from SRAM" OFF)

# Pull in Raspberry Pi Pico SDK (must be before project)
include(pico_sdk_import.cmake)

project(picocalc-rogue C CXX ASM)

# Initialise the Raspberry Pi Pico SDK
pico_sdk_init()

set(STARTER_KIT_SOURCES
    modules/picocalc-text-starter/drivers/audio.c
    modules/picocalc-text-starter/drivers/clib.c
    modules/picocalc-text-starter/drivers/font-5x10.c
    modules/picocalc-text-starter/drivers/font-8x10.c
    modules/picocalc-text-starter/drivers/lcd.c
    modules/picocalc-text-starter/drivers/southbridge.c
)

# The card: ChaN's FatFs, as the text starter (v0.17) builds it
include(${CMAKE_CURRENT_LIST_DIR}/modules/picocalc-extras/fatfs/fatfs.cmake)
picocalc_fatfs(${CMAKE_CURRENT_LIST_DIR}/modules/picocalc-text-starter)

# A Bluetooth keyboard beside the PicoCalc's own, paired once with btpair
if (PICOCALC_ROGUE_BLUETOOTH)
    include(${CMAKE_CURRENT_LIST_DIR}/modules/picocalc-extras/bluetooth/bluetooth.cmake)
endif()

file(GLOB PICOCALC_SOURCES CONFIGURE_DEPENDS
    picocalc/*.c
)

add_custom_command(
    OUTPUT ${CMAKE_CURRENT_LIST_DIR}/rogue/.patched
    COMMAND ${CMAKE_COMMAND} -E rm -rf ${CMAKE_CURRENT_LIST_DIR}/rogue
    COMMAND ${CMAKE_COMMAND} -E copy_directory
            ${CMAKE_CURRENT_LIST_DIR}/modules/rogue
            ${CMAKE_CURRENT_LIST_DIR}/rogue
    COMMAND bash ${CMAKE_CURRENT_LIST_DIR}/scripts/apply_rogue_patches.sh
    COMMAND ${CMAKE_COMMAND} -E touch ${CMAKE_CURRENT_LIST_DIR}/rogue/.patched
    DEPENDS ${CMAKE_CURRENT_LIST_DIR}/patches/rogue.patch
            ${CMAKE_CURRENT_LIST_DIR}/scripts/apply_rogue_patches.sh
    WORKING_DIRECTORY ${CMAKE_CURRENT_LIST_DIR}
    COMMENT "Copying and patching rogue sources"
    VERBATIM
)

add_custom_target(patch_rogue ALL
    DEPENDS ${CMAKE_CURRENT_LIST_DIR}/rogue/.patched
)

file(GLOB ROGUE_SOURCES CONFIGURE_DEPENDS
    rogue/*.c
)

add_custom_command(
    OUTPUT ${CMAKE_CURRENT_LIST_DIR}/pdcurses/.patched
    COMMAND ${CMAKE_COMMAND} -E rm -rf ${CMAKE_CURRENT_LIST_DIR}/pdcurses
    COMMAND ${CMAKE_COMMAND} -E copy_directory
            ${CMAKE_CURRENT_LIST_DIR}/modules/PDCurses/pdcurses
            ${CMAKE_CURRENT_LIST_DIR}/pdcurses
    COMMAND bash ${CMAKE_CURRENT_LIST_DIR}/scripts/apply_pdcurses_patches.sh
    COMMAND ${CMAKE_COMMAND} -E touch ${CMAKE_CURRENT_LIST_DIR}/pdcurses/.patched
    DEPENDS ${CMAKE_CURRENT_LIST_DIR}/patches/pdcurses.patch
            ${CMAKE_CURRENT_LIST_DIR}/scripts/apply_pdcurses_patches.sh
    WORKING_DIRECTORY ${CMAKE_CURRENT_LIST_DIR}
    COMMENT "Copying and patching pdcurses sources"
    VERBATIM
)

add_custom_target(patch_pdcurses ALL
    DEPENDS ${CMAKE_CURRENT_LIST_DIR}/pdcurses/.patched
)

file(GLOB PDCURSES_SOURCES CONFIGURE_DEPENDS
    pdcurses/*.c
)

add_executable(picocalc-rogue
    ${PDCURSES_SOURCES}
    ${STARTER_KIT_SOURCES}
    ${PICOCALC_SOURCES}
    ${ROGUE_SOURCES}
    main.c
    )

add_dependencies(picocalc-rogue patch_rogue patch_pdcurses)

if (PICOCALC_ROGUE_BLUETOOTH)
    target_link_libraries(picocalc-rogue picocalc_btkbd)
    target_compile_definitions(picocalc-rogue PRIVATE PICOCALC_ROGUE_BLUETOOTH=1)
    set_target_properties(picocalc-rogue PROPERTIES OUTPUT_NAME picocalc-rogue-bt)
endif()

# A no_flash build is loaded into SRAM by UF2 Loader without touching flash
if (PICOCALC_ROGUE_NO_FLASH)
    pico_set_binary_type(picocalc-rogue no_flash)
    set_target_properties(picocalc-rogue PROPERTIES OUTPUT_NAME picocalc-rogue-noflash)
endif()

# Add executable. Default name is the project name, version, url
pico_set_program_name(picocalc-rogue "picocalc-rogue")
pico_set_program_version(picocalc-rogue "${PICOCALC_ROGUE_VERSION}")
pico_set_program_url(picocalc-rogue "https://github.com/BlairLeduc/picocalc-rogue")

# Generate PIO header
pico_generate_pio_header(picocalc-rogue ${CMAKE_CURRENT_LIST_DIR}/modules/picocalc-text-starter/drivers/audio.pio)

target_compile_definitions(picocalc-rogue PUBLIC
    HAVE_CONFIG_H=1
    )

# Modify the below lines to enable/disable output over UART/USB
pico_enable_stdio_uart(picocalc-rogue 0)
pico_enable_stdio_usb(picocalc-rogue 0)

configure_file(
    ${CMAKE_CURRENT_SOURCE_DIR}/version.h.in
    ${CMAKE_CURRENT_BINARY_DIR}/version.h
    @ONLY
)

# Add the standard library to the build
target_link_libraries(picocalc-rogue
    picocalc_fs
    pico_stdlib
    pico_printf
    pico_rand
    pico_bootrom
    hardware_gpio
    hardware_i2c
    hardware_spi
    hardware_pio
    hardware_clocks)

# The RP2350's always-on timer, for the time the shell keeps
if (TARGET hardware_powman)
    target_link_libraries(picocalc-rogue hardware_powman)
endif()

# Add the standard include files to the build
target_include_directories(picocalc-rogue PRIVATE
    ${CMAKE_CURRENT_LIST_DIR}
    ${CMAKE_CURRENT_LIST_DIR}/rogue
    ${CMAKE_CURRENT_LIST_DIR}/pdcurses
    ${CMAKE_CURRENT_LIST_DIR}/modules/PDCurses
    ${CMAKE_CURRENT_LIST_DIR}/modules/picocalc-text-starter
    ${CMAKE_CURRENT_LIST_DIR}/picocalc
)

pico_add_extra_outputs(picocalc-rogue)
