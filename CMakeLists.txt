# test_Streamer: builds the whole program (CLI `streamer`, library streamer_core, and, when a Slang compiler
# is available or -DSTREAMER_GUI=ON, the Vulkan GUI `streamer_gui` and the Debug-only `streamer_gui_capture`)
# and registers its only automated test, `streamer_gui_selftest` (`streamer_gui --selftest`, headless: no
# window, no GPU, no network).
#
# The program lives in a SIBLING repository (src_Streamer); the documentation in another (doc_Streamer).
# Nothing is nested; override the paths with the cache variables:
#
#   cmake -S test_Streamer -B build -G Ninja && cmake --build build && ctest --test-dir build
#
# src_Streamer needs its submodules checked out (git submodule update --init --recursive; this includes
# src_VkCanvasLbLaw and src_VulkanFontEngine), and the sibling repos test_VkCanvasLbLaw (Wayland glue) and test_VulkanFontEngine.
# CMake downloads CLI11, tomlplusplus and the SQLite amalgamation at configure time (network). The Android
# app is NOT built or tested from here.
cmake_minimum_required(VERSION 3.22)
project(streamer_tests LANGUAGES C CXX)

set(STREAMER_SRC_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../src_Streamer" CACHE PATH
    "Path of the Streamer repository (src_Streamer)")
set(STREAMER_DOC_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../doc_Streamer" CACHE PATH
    "Path of the Streamer documentation repository (doc_Streamer)")

get_filename_component(STREAMER_SRC_DIR "${STREAMER_SRC_DIR}" ABSOLUTE BASE_DIR "${CMAKE_BINARY_DIR}")
get_filename_component(STREAMER_DOC_DIR "${STREAMER_DOC_DIR}" ABSOLUTE BASE_DIR "${CMAKE_BINARY_DIR}")
if(NOT EXISTS "${STREAMER_SRC_DIR}/CMakeLists.txt" OR NOT EXISTS "${STREAMER_SRC_DIR}/src/download.cpp")
  message(FATAL_ERROR
    "test_Streamer: the program (src_Streamer) was not found at '${STREAMER_SRC_DIR}'.\n"
    "Clone/place src_Streamer next to test_Streamer, or pass -DSTREAMER_SRC_DIR=/path/to/src_Streamer.")
endif()
if(NOT EXISTS "${STREAMER_DOC_DIR}/README.md")
  message(STATUS "test_Streamer: doc_Streamer not found at '${STREAMER_DOC_DIR}' (no test needs it).")
endif()

# The monolith's top-level project() set CMAKE_BUILD_TYPE to Release by default; the original test run used
# Debug (which also builds streamer_gui_capture). Debug is the default of this repository.
if(NOT CMAKE_BUILD_TYPE AND NOT CMAKE_CONFIGURATION_TYPES)
  set(CMAKE_BUILD_TYPE Debug CACHE STRING "Build type" FORCE)
endif()

enable_testing()

# Linux Wayland window glue (not part of src_): the working copy kept in test_VkCanvasLbLaw
# (recipe: doc_VkCanvasLbLaw/recipes/RECIPE_LINUX_WAYLAND.tex). Must be set before src_Streamer is added.
set(STREAMER_GLUE_LINUX_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../test_VkCanvasLbLaw/glue/linux" CACHE PATH
    "Wayland glue used to build the GUI")
# app_shell's min-text-size generator lives in test_VulkanFontEngine (needs its FreeType submodule).
set(FONT_ENGINE_TEST_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../test_VulkanFontEngine" CACHE PATH
    "test_VulkanFontEngine checkout (tools/min_text_size)")

# The program as a subproject (same target names as the monolith).
add_subdirectory("${STREAMER_SRC_DIR}" "${CMAKE_CURRENT_BINARY_DIR}/program")

# ── Developer CLI `streamer` (cli/main.cpp) ─────────────────────────────────
# It used to be src/main.cpp. A command-line front end is a developer tool, so it lives here; the essential
# repository only provides streamer_core (backend shared by the GUI and this CLI). Output: <build>/streamer, as before.
include(FetchContent)
FetchContent_Declare(CLI11
    GIT_REPOSITORY https://github.com/CLIUtils/CLI11.git
    GIT_TAG        v2.4.2
)
FetchContent_MakeAvailable(CLI11)
add_executable(streamer cli/main.cpp)
# Same standard as src_Streamer (its CMAKE_CXX_STANDARD is directory-scoped): the CLI uses std::filesystem::path::u8string()
# as std::string, which only compiles as C++17.
set_target_properties(streamer PROPERTIES CXX_STANDARD 17 CXX_STANDARD_REQUIRED ON)
target_link_libraries(streamer PRIVATE streamer_core CLI11::CLI11)
if(MSVC)
    target_compile_options(streamer PRIVATE /MP /W3 /utf-8
        $<$<CONFIG:Release>:/O2> $<$<CONFIG:Release>:/Ob2>
        $<$<CONFIG:Release>:/arch:AVX2>)
endif()

# ── streamer_gui_capture: headless, native-resolution UI screenshot tool (tools/capture) ──
# Debug-only, Linux-only. Needs the GUI to be configured (it reuses its shader and font targets).
if(TARGET streamer_gui AND CMAKE_BUILD_TYPE STREQUAL "Debug" AND NOT WIN32 AND NOT ANDROID)
    add_subdirectory(tools/capture)
endif()

# Same name and command as the monolith's gui/CMakeLists.txt (desktop only, when the GUI is built).
if(TARGET streamer_gui AND NOT ANDROID)
  add_test(NAME streamer_gui_selftest COMMAND streamer_gui --selftest)
endif()
