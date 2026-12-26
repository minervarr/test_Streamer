# streamer_gui_capture — headless, native-resolution UI screenshot tool (developer tooling; was gui/tools/capture in
# src_Streamer). Debug-only, Linux-only: needs FileAssetReader from vk_canvas_wayland, no compositor otherwise.
#
# gui_main.cc and streamer_app.cc are compiled HERE on purpose: this tool drives the real application rather than
# replicating it, so it compiles the real frame loop and the real AppView. That is what makes a capture evidence.
#
# Included from test_Streamer/CMakeLists.txt after add_subdirectory(src_Streamer), so the cache variables
# (VK_CANVAS_DIR) and the global targets of the GUI (shaders, vk_canvas_*, app_shell, generate_ui_min_text_size)
# already exist. The executable lands next to streamer_gui (<build>/program/gui) because FileAssetReader reads
# <exe dir>/assets/, which streamer_gui's build already filled (shaders, fonts).
# capture.hh/capture.cc of the canvas live in test_VkCanvasLbLaw/capture (they are a test tool, not essential).
set(STREAMER_CAPTURE_HEADER_DIR "${CMAKE_CURRENT_SOURCE_DIR}/../../../test_VkCanvasLbLaw/capture" CACHE PATH
    "test_VkCanvasLbLaw/capture")
set(_gui_src "${STREAMER_SRC_DIR}/gui/src")
set(_gui_bin "${CMAKE_BINARY_DIR}/program/gui")

add_executable(streamer_gui_capture
    main.cc
    ${_gui_src}/gui_main.cc
    ${_gui_src}/streamer_app.cc
    ${_gui_src}/fonts.cc
    ${_gui_src}/library_controller.cc
    ${_gui_src}/library_view.cc
    ${_gui_src}/query_dsl.cc
    ${_gui_src}/search_controller.cc
    ${_gui_src}/settings_controller.cc
    ${_gui_src}/views.cc
)
foreach(_cfg "" _DEBUG _RELEASE _RELWITHDEBINFO _MINSIZEREL)
    set_target_properties(streamer_gui_capture PROPERTIES RUNTIME_OUTPUT_DIRECTORY${_cfg} "${_gui_bin}")
endforeach()
# Same C++17 as src_Streamer (directory-scoped there); GCC would default to C++20 where u8string() breaks.
set_target_properties(streamer_gui_capture PROPERTIES CXX_STANDARD 17 CXX_STANDARD_REQUIRED ON)
add_dependencies(streamer_gui_capture gui_shared_shaders gui_compute_shaders gui_shaders generate_ui_min_text_size)
target_include_directories(streamer_gui_capture PRIVATE
    ${_gui_src}
    ${STREAMER_CAPTURE_HEADER_DIR}   # capture.hh (headless capture of the canvas)
    ${VK_CANVAS_DIR}/app_shell
)
# app_shell but NOT app_shell_wayland: the portable half supplies Host, AppView and FrameInputView, while the Wayland
# half also brings a main() of its own, which would collide with this tool's. vk_canvas_wayland stays for
# FileAssetReader — no compositor is contacted, only the filesystem.
target_link_libraries(streamer_gui_capture PRIVATE
    vk_canvas_engine vk_canvas_text vk_canvas_ui vk_canvas_wayland streamer_core app_shell
)
