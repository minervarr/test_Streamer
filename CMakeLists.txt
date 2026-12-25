# test-streamer: builds the whole program (CLI `streamer`, library streamer_core, and, when a Slang compiler
# is available or -DSTREAMER_GUI=ON, the Vulkan GUI `streamer_gui` and the Debug-only `streamer_gui_capture`)
# and registers its only automated test, `streamer_gui_selftest` (`streamer_gui --selftest`, headless: no
# window, no GPU, no network).
#
# The program lives in a SIBLING repository (src-streamer); the documentation in another (doc-streamer).
# Nothing is nested; override the paths with the cache variables:
#
#   cmake -S test-streamer -B build -G Ninja && cmake --build build && ctest --test-dir build
#
# src-streamer needs its submodules checked out (git submodule update --init --recursive), and the sibling
# repositories src-vulkan-canvas-engine and src-vulkan-font-engine (or -DVK_CANVAS_DIR=... -DFONT_ENGINE_DIR=...).
# CMake downloads CLI11, tomlplusplus and the SQLite amalgamation at configure time (network). The Android
# app is NOT built or tested from here.
cmake_minimum_required(VERSION 3.22)
project(streamer_tests LANGUAGES C CXX)

set(STREAMER_SRC_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../src-streamer" CACHE PATH
    "Path of the Streamer repository (src-streamer)")
set(STREAMER_DOC_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../doc-streamer" CACHE PATH
    "Path of the Streamer documentation repository (doc-streamer)")

get_filename_component(STREAMER_SRC_DIR "${STREAMER_SRC_DIR}" ABSOLUTE BASE_DIR "${CMAKE_BINARY_DIR}")
get_filename_component(STREAMER_DOC_DIR "${STREAMER_DOC_DIR}" ABSOLUTE BASE_DIR "${CMAKE_BINARY_DIR}")
if(NOT EXISTS "${STREAMER_SRC_DIR}/CMakeLists.txt" OR NOT EXISTS "${STREAMER_SRC_DIR}/src/download.cpp")
  message(FATAL_ERROR
    "test-streamer: the program (src-streamer) was not found at '${STREAMER_SRC_DIR}'.\n"
    "Clone/place src-streamer next to test-streamer, or pass -DSTREAMER_SRC_DIR=/path/to/src-streamer.")
endif()
if(NOT EXISTS "${STREAMER_DOC_DIR}/README.md")
  message(STATUS "test-streamer: doc-streamer not found at '${STREAMER_DOC_DIR}' (no test needs it).")
endif()

# The monolith's top-level project() set CMAKE_BUILD_TYPE to Release by default; the original test run used
# Debug (which also builds streamer_gui_capture). Debug is the default of this repository.
if(NOT CMAKE_BUILD_TYPE AND NOT CMAKE_CONFIGURATION_TYPES)
  set(CMAKE_BUILD_TYPE Debug CACHE STRING "Build type" FORCE)
endif()

enable_testing()

# The program as a subproject (same target names as the monolith).
add_subdirectory("${STREAMER_SRC_DIR}" "${CMAKE_CURRENT_BINARY_DIR}/program")

# Same name and command as the monolith's gui/CMakeLists.txt (desktop only, when the GUI is built).
if(TARGET streamer_gui AND NOT ANDROID)
  add_test(NAME streamer_gui_selftest COMMAND streamer_gui --selftest)
endif()
