cmake_minimum_required(VERSION 3.16)
project(asf4 LANGUAGES C ASM)

set(ASF_MCU "" CACHE STRING "MCU define for CMSIS (e.g. __SAMD21J18A__)")


if(EXISTS "${CMAKE_CURRENT_LIST_DIR}/config")
    set(_asf_default_config "${CMAKE_CURRENT_LIST_DIR}/config")
else()
    set(_asf_default_config "")
endif()
set(ASF_CONFIG_DIR "${_asf_default_config}" CACHE PATH "Directory containing ASF config headers")

# ---------------------------------------------------------------------------
# Library
# ---------------------------------------------------------------------------
add_library(hal_cmsis INTERFACE)
add_library(asf4::hal_cmsis ALIAS hal_cmsis)

set(ASF_ROOT ${CMAKE_CURRENT_LIST_DIR})

file(GLOB_RECURSE ASF_SOURCES
    CONFIGURE_DEPENDS
    ${ASF_ROOT}/hal/*.c
    ${ASF_ROOT}/hpl/*.c
    ${ASF_ROOT}/samd21a/gcc/*.c
    ${ASF_ROOT}/usb/*.c
)

target_sources(hal_cmsis INTERFACE ${ASF_SOURCES})

target_include_directories(hal_cmsis INTERFACE
    ${ASF_ROOT}
    ${ASF_ROOT}/CMSIS/Core/Include

    ${ASF_ROOT}/hal/include
    ${ASF_ROOT}/hal/src
    ${ASF_ROOT}/hal/utils/include
    ${ASF_ROOT}/hal/utils/src

    ${ASF_ROOT}/hpl/core
    ${ASF_ROOT}/hpl/adc
    ${ASF_ROOT}/hpl/dmac
    ${ASF_ROOT}/hpl/eic
    ${ASF_ROOT}/hpl/gclk
    ${ASF_ROOT}/hpl/nvmctrl
    ${ASF_ROOT}/hpl/pm
    ${ASF_ROOT}/hpl/port
    ${ASF_ROOT}/hpl/rtc
    ${ASF_ROOT}/hpl/sercom
    ${ASF_ROOT}/hpl/sysctrl
    ${ASF_ROOT}/hpl/tc
    ${ASF_ROOT}/hpl/wdt

    ${ASF_ROOT}/hri

    ${ASF_ROOT}/samd21a
    ${ASF_ROOT}/samd21a/include
    ${ASF_ROOT}/samd21a/include/component
    ${ASF_ROOT}/samd21a/include/instance
    ${ASF_ROOT}/samd21a/include/pio
    ${ASF_ROOT}/samd21a/gcc
    ${ASF_ROOT}/samd21a/gcc/gcc

    ${ASF_ROOT}/usb
    ${ASF_ROOT}/usb/class/cdc
    ${ASF_ROOT}/usb/class/cdc/device
    ${ASF_ROOT}/usb/device
)

if(ASF_CONFIG_DIR)
    target_include_directories(hal_cmsis INTERFACE ${ASF_CONFIG_DIR})
endif()

if(ASF_MCU)
    target_compile_definitions(hal_cmsis INTERFACE ${ASF_MCU})
endif()

target_compile_options(hal_cmsis INTERFACE -mcpu=cortex-m0plus -mthumb)
target_link_options(hal_cmsis INTERFACE    -mcpu=cortex-m0plus -mthumb)