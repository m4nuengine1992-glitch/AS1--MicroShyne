cmake_minimum_required(VERSION 3.22)

project(iRigHD2Shine VERSION 2.0.0 LANGUAGES C CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

if(MSVC)
    set(CMAKE_MSVC_RUNTIME_LIBRARY "MultiThreaded$<$<CONFIG:Debug>:Debug>")
    add_compile_options(/utf-8)
endif()

set(IRIG_JUCE_DIR "" CACHE PATH "Path to a JUCE source tree")
if(IRIG_JUCE_DIR STREQUAL "" AND DEFINED ENV{JUCE_DIR})
    set(IRIG_JUCE_DIR "$ENV{JUCE_DIR}")
endif()
if(IRIG_JUCE_DIR STREQUAL "" AND EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/external/JUCE/CMakeLists.txt")
    set(IRIG_JUCE_DIR "${CMAKE_CURRENT_SOURCE_DIR}/external/JUCE")
endif()

if(NOT IRIG_JUCE_DIR STREQUAL "")
    add_subdirectory("${IRIG_JUCE_DIR}" "${CMAKE_BINARY_DIR}/juce" EXCLUDE_FROM_ALL)
else()
    include(FetchContent)
    FetchContent_Declare(juce
        URL https://codeload.github.com/juce-framework/JUCE/tar.gz/ae9ad0d7bc5f7a96d11c69b23c1560132aadb99a # 9.0.7
        URL_HASH SHA256=3c9aff1431b167a504db8d1723a535eb6a8179058505eaa619f6043a715a3235)
    FetchContent_MakeAvailable(juce)
endif()

juce_add_plugin(iRigHD2Shine
    COMPANY_NAME "FINSTA AUDIOWORKS"
    IS_SYNTH FALSE
    NEEDS_MIDI_INPUT FALSE
    NEEDS_MIDI_OUTPUT FALSE
    IS_MIDI_EFFECT FALSE
    EDITOR_WANTS_KEYBOARD_FOCUS FALSE
    COPY_PLUGIN_AFTER_BUILD FALSE
    PLUGIN_MANUFACTURER_CODE FnAw
    PLUGIN_CODE IrH2
    FORMATS VST3 Standalone
    PRODUCT_NAME "iRig HD2 Shine"
)

juce_add_binary_data(iRigHD2ShineData
    HEADER_NAME BinaryData.h
    NAMESPACE BinaryData
    SOURCES
        Assets/finsta-audioworks-logo.png
)

target_sources(iRigHD2Shine
    PRIVATE
        Source/PluginProcessor.cpp
        Source/PluginEditor.cpp
)

target_compile_definitions(iRigHD2Shine
    PUBLIC
        JUCE_WEB_BROWSER=0
        JUCE_USE_CURL=0
        JUCE_VST3_CAN_REPLACE_VST2=0
)

target_link_libraries(iRigHD2Shine
    PRIVATE
        iRigHD2ShineData
        juce::juce_audio_utils
        juce::juce_dsp
    PUBLIC
        juce::juce_recommended_config_flags
        juce::juce_recommended_lto_flags
        juce::juce_recommended_warning_flags
)
