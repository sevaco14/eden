# SPDX-FileCopyrightText: Copyright 2026 Eden Emulator Project
# SPDX-License-Identifier: GPL-3.0-or-later

# SPDX-FileCopyrightText: 2023 yuzu Emulator Project
# SPDX-License-Identifier: GPL-3.0-or-later

add_library(yuzu-android SHARED
    emu_window/emu_window.cpp
    emu_window/emu_window.h
    applets/software_keyboard.cpp
    applets/software_keyboard.h
    applets/web_browser.cpp
    applets/web_browser.h
    multiplayer/multiplayer.cpp
    multiplayer/multiplayer.h
    native.cpp
    native.h
    native_config.cpp
    native_freedreno.cpp
    android_settings.cpp
    game_metadata.cpp
    native_log.cpp
    android_config.cpp
    android_config.h
    native_input.cpp
    # native_post_processing.cpp moved to yuzu_android_json_modules below
)

set_target_properties(yuzu-android PROPERTIES CXX_SCAN_FOR_MODULES OFF)

add_library(yuzu_android_json_modules OBJECT
    native_post_processing.cpp
)
target_link_libraries(yuzu_android_json_modules PRIVATE Boost::algorithm Threads::Threads jacinth::jacinth)
target_include_directories(yuzu_android_json_modules PRIVATE
    ${CMAKE_SOURCE_DIR}/src
    ${CMAKE_CURRENT_SOURCE_DIR}/..
    ${CMAKE_SOURCE_DIR}/.cache/cpm/simpleini/v4.25
    ${CMAKE_SOURCE_DIR}/.cache/cpm/frozen/61dce5ae18/include
)
target_compile_definitions(yuzu_android_json_modules PRIVATE ARCHITECTURE_arm64=1 HAS_RESHADE)
target_sources(yuzu-android PRIVATE $<TARGET_OBJECTS:yuzu_android_json_modules>)
add_dependencies(yuzu-android yuzu_android_json_modules)

set_property(TARGET yuzu-android PROPERTY IMPORTED_LOCATION ${FFmpeg_LIBRARY_DIR})

target_link_libraries(yuzu-android PRIVATE audio_core common core input_common frontend_common video_core)
if (ENABLE_WEB_SERVICE)
    target_link_libraries(yuzu-android PRIVATE web_service)
endif()
target_link_libraries(yuzu-android PRIVATE android camera2ndk EGL glad jnigraphics log GLESv2)
if (ARCHITECTURE_arm64)
    target_link_libraries(yuzu-android PRIVATE adrenotools)
endif()

target_link_libraries(yuzu-android PRIVATE ${FFmpeg_LIBRARIES} OpenSSL::SSL jacinth::jacinth)
if (ENABLE_UPDATE_CHECKER)
    target_compile_definitions(yuzu-android PUBLIC ENABLE_UPDATE_CHECKER)
endif()

set(CPACK_PACKAGE_EXECUTABLES ${CPACK_PACKAGE_EXECUTABLES} yuzu-android)

target_link_options(yuzu-android PRIVATE "-Wl,-Bsymbolic")
