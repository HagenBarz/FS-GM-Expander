cmake_minimum_required(VERSION 3.22)

# ===========================================================================
# Plugin-specific configuration
# ===========================================================================
set(PLUGIN_TARGET            "FSGMExpander")
set(PLUGIN_PRODUCT_NAME      "FS-GM-Expander")
set(PLUGIN_DESCRIPTION       "FS-GM-Expander")
set(PLUGIN_BUNDLE_ID         "com.HabatheJut.FSGMExpander")
set(PLUGIN_MANUFACTURER_CODE "HbTJ")
set(PLUGIN_CODE              "FSGM")
set(PLUGIN_VERSION           "1.0.0" CACHE STRING "Plugin version (major.minor.patch)")

set(PLUGIN_IS_SYNTH          TRUE)
set(PLUGIN_NEEDS_MIDI_INPUT  TRUE)
set(PLUGIN_NEEDS_MIDI_OUTPUT TRUE)
set(PLUGIN_IS_MIDI_EFFECT    FALSE)
set(PLUGIN_VST3_CATEGORIES   Instrument Synth)
set(PLUGIN_LV2_URI           "https://hagenbarz.de/plugins/${PLUGIN_TARGET}")
set(PLUGIN_LV2_CLASS         InstrumentPlugin)

set(PLUGIN_SOURCES
    Source/PluginProcessor.cpp
    Source/PluginEditor.cpp
)

set(PLUGIN_JUCE_LIBS
    juce::juce_audio_utils
)

# ===========================================================================
# Linux-only portable CMake build setup
# ===========================================================================
project(${PLUGIN_TARGET} VERSION ${PLUGIN_VERSION} LANGUAGES C CXX)

if(NOT UNIX OR APPLE)
    message(FATAL_ERROR "FS-GM-Expander currently supports Linux builds only.")
endif()

if(CMAKE_BINARY_DIR MATCHES "'")
    message(FATAL_ERROR
        "CMAKE_BINARY_DIR contains a single quote ('): ${CMAKE_BINARY_DIR}\n"
        "JUCE's vst3_helper post-build command uses shell redirection that breaks on single quotes in the build path.\n"
        "Please pass an out-of-tree build directory without quotes (e.g. -B /tmp/plugin-build).")
endif()

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)
set(CMAKE_POSITION_INDEPENDENT_CODE ON)
set(CMAKE_C_VISIBILITY_PRESET hidden)
set(CMAKE_CXX_VISIBILITY_PRESET hidden)
set(CMAKE_VISIBILITY_INLINES_HIDDEN ON)

# ---------------------------------------------------------------------------
# External dependencies (FluidSynth)
# ---------------------------------------------------------------------------
find_package(PkgConfig REQUIRED)
pkg_check_modules(FLUIDSYNTH REQUIRED IMPORTED_TARGET fluidsynth)

# ---------------------------------------------------------------------------
# Optimisations
# ---------------------------------------------------------------------------
option(PLUGIN_AGGRESSIVE_OPT "Use -O3 + LTO + sse4.1" ON)

if(PLUGIN_AGGRESSIVE_OPT)
    set(CMAKE_C_FLAGS_RELEASE          "-O3 -DNDEBUG" CACHE STRING "" FORCE)
    set(CMAKE_CXX_FLAGS_RELEASE        "-O3 -DNDEBUG" CACHE STRING "" FORCE)
    set(CMAKE_C_FLAGS_RELWITHDEBINFO   "-O3 -g -DNDEBUG" CACHE STRING "" FORCE)
    set(CMAKE_CXX_FLAGS_RELWITHDEBINFO "-O3 -g -DNDEBUG" CACHE STRING "" FORCE)
endif()

# ---------------------------------------------------------------------------
# JUCE (uses local JUCE_DIR / ENV{JUCE_DIR} if available, else FetchContent)
# ---------------------------------------------------------------------------
set(JUCE_DIR "" CACHE PATH "Path to a local JUCE checkout")
set(JUCE_GIT_TAG "9.0.7" CACHE STRING "JUCE git tag")
option(PLUGIN_COPY_AFTER_BUILD "Copy plugins after build" OFF)

if(NOT JUCE_DIR AND DEFINED ENV{JUCE_DIR} AND EXISTS "$ENV{JUCE_DIR}/CMakeLists.txt")
    set(JUCE_DIR "$ENV{JUCE_DIR}")
endif()

if(JUCE_DIR AND EXISTS "${JUCE_DIR}/CMakeLists.txt")
    message(STATUS "Using local JUCE at ${JUCE_DIR}")
    add_subdirectory("${JUCE_DIR}" "${CMAKE_CURRENT_BINARY_DIR}/JUCE" EXCLUDE_FROM_ALL)
else()
    include(FetchContent)
    message(STATUS "Fetching JUCE ${JUCE_GIT_TAG}")
    FetchContent_Declare(
        JUCE
        GIT_REPOSITORY https://github.com/juce-framework/JUCE.git
        GIT_TAG        ${JUCE_GIT_TAG}
        GIT_SHALLOW    TRUE
    )
    FetchContent_MakeAvailable(JUCE)
endif()

# ---------------------------------------------------------------------------
# Plugin formats & target
# ---------------------------------------------------------------------------
set(PLUGIN_FORMATS LV2 VST3 Standalone CACHE STRING "Plugin formats")

set(_extra_plugin_args "")
if(DEFINED ENV{HOME} AND NOT DEFINED ENV{CI})
    list(APPEND _extra_plugin_args VST3_COPY_DIR "$ENV{HOME}/.vst3/Haba the Jut")
endif()

juce_add_plugin(${PLUGIN_TARGET}
    VERSION                     "${PROJECT_VERSION}"
    COMPANY_NAME                "Haba the Jut"
    COMPANY_WEBSITE             "https://hagenbarz.de"
    COMPANY_EMAIL               "mail@hagenbarz.de"
    COMPANY_COPYRIGHT           "Copyright (C) Haba the Jut"
    BUNDLE_ID                   "${PLUGIN_BUNDLE_ID}"
    PLUGIN_MANUFACTURER_CODE    ${PLUGIN_MANUFACTURER_CODE}
    PLUGIN_CODE                 ${PLUGIN_CODE}
    PRODUCT_NAME                "${PLUGIN_PRODUCT_NAME}"
    PLUGIN_NAME                 "${PLUGIN_PRODUCT_NAME}"
    DESCRIPTION                 "${PLUGIN_DESCRIPTION}"
    IS_SYNTH                    ${PLUGIN_IS_SYNTH}
    NEEDS_MIDI_INPUT            ${PLUGIN_NEEDS_MIDI_INPUT}
    NEEDS_MIDI_OUTPUT           ${PLUGIN_NEEDS_MIDI_OUTPUT}
    IS_MIDI_EFFECT              ${PLUGIN_IS_MIDI_EFFECT}
    EDITOR_WANTS_KEYBOARD_FOCUS FALSE
    COPY_PLUGIN_AFTER_BUILD     ${PLUGIN_COPY_AFTER_BUILD}
    FORMATS                     ${PLUGIN_FORMATS}
    VST3_CATEGORIES             ${PLUGIN_VST3_CATEGORIES}
    LV2URI                      "${PLUGIN_LV2_URI}"
    LV2_PLUGIN_CLASS            ${PLUGIN_LV2_CLASS}
    NEEDS_WEB_BROWSER           FALSE
    NEEDS_CURL                  FALSE
    ${_extra_plugin_args}
)

juce_generate_juce_header(${PLUGIN_TARGET})

target_sources(${PLUGIN_TARGET}
    PRIVATE
        ${PLUGIN_SOURCES}
)

target_compile_options(${PLUGIN_TARGET}
    PRIVATE
        -ffunction-sections
        -fdata-sections
)

if(PLUGIN_AGGRESSIVE_OPT)
    target_compile_options(${PLUGIN_TARGET}
        PRIVATE
            -fno-math-errno
            -fno-trapping-math
    )
    if(CMAKE_SYSTEM_PROCESSOR MATCHES "x86_64|AMD64")
        target_compile_options(${PLUGIN_TARGET} PRIVATE -msse4.1)
    endif()
endif()

target_compile_definitions(${PLUGIN_TARGET}
    PUBLIC
        JUCE_WEB_BROWSER=0
        JUCE_USE_CURL=0
        JUCE_VST3_CAN_REPLACE_VST2=0
        JUCE_STRICT_REFCOUNTEDPOINTER=1
)

target_link_libraries(${PLUGIN_TARGET}
    PRIVATE
        ${PLUGIN_JUCE_LIBS}
        PkgConfig::FLUIDSYNTH
    PUBLIC
        juce::juce_recommended_config_flags
        $<$<BOOL:${PLUGIN_AGGRESSIVE_OPT}>:juce::juce_recommended_lto_flags>
        juce::juce_recommended_warning_flags
)

target_link_options(${PLUGIN_TARGET}
    PUBLIC
        -Wl,--gc-sections
        $<$<AND:$<BOOL:${PLUGIN_AGGRESSIVE_OPT}>,$<CXX_COMPILER_ID:GNU>,$<OR:$<CONFIG:Release>,$<CONFIG:RelWithDebInfo>>>:-flto=auto>
)

# ---------------------------------------------------------------------------
# Mixbus / older bundled libfreetype.so.6 compatibility
# Limit HarfBuzz's FreeType COLRv1 feature detection to FreeType 2.9 so the
# plugin does not require FT_Get_Paint / FT_Palette_* symbols missing in
# hosts that bundle an older libfreetype.so.6 (e.g. Harrison Mixbus).
# ---------------------------------------------------------------------------
set(_ft_compat_header "${CMAKE_CURRENT_BINARY_DIR}/freetype_compat.h")
file(WRITE "${_ft_compat_header}"
"#pragma once\n"
"#include <ft2build.h>\n"
"#include FT_FREETYPE_H\n"
"#undef FREETYPE_MINOR\n"
"#define FREETYPE_MINOR 9\n"
)

get_target_property(_juce_gfx_sources juce::juce_graphics INTERFACE_SOURCES)
if(_juce_gfx_sources)
    foreach(_src IN LISTS _juce_gfx_sources)
        if(_src MATCHES "juce_graphics_Harfbuzz\\.cpp$")
            set_source_files_properties("${_src}" PROPERTIES
                COMPILE_OPTIONS "-include;${_ft_compat_header}"
            )
        endif()
    endforeach()
endif()
