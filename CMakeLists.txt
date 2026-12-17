cmake_minimum_required(VERSION 3.22)

file(READ "${CMAKE_CURRENT_LIST_DIR}/qpm2.json" QPM_MANIFEST)
string(JSON PACKAGE_ID GET "${QPM_MANIFEST}" id)
string(JSON PACKAGE_VERSION GET "${QPM_MANIFEST}" version)

if(EXISTS "${CMAKE_CURRENT_LIST_DIR}/ndkpath.txt")
    file(STRINGS "${CMAKE_CURRENT_LIST_DIR}/ndkpath.txt" ANDROID_NDK_PATH LIMIT_COUNT 1)
elseif(DEFINED ENV{ANDROID_NDK_HOME})
    set(ANDROID_NDK_PATH "$ENV{ANDROID_NDK_HOME}")
else()
    message(FATAL_ERROR "Run qpm2 ndk resolve before configuring")
endif()
file(TO_CMAKE_PATH "${ANDROID_NDK_PATH}" ANDROID_NDK_PATH)
set(CMAKE_TOOLCHAIN_FILE "${ANDROID_NDK_PATH}/build/cmake/android.toolchain.cmake")
set(ANDROID_PLATFORM 24)
set(ANDROID_ABI arm64-v8a)
set(ANDROID_STL c++_static)
set(ANDROID_USE_LEGACY_TOOLCHAIN_FILE OFF)

project(beatsaverplusplus LANGUAGES C CXX)
set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)
set(CMAKE_CXX_VISIBILITY_PRESET hidden)
set(CMAKE_VISIBILITY_INLINES_HIDDEN ON)

include(cmake/qpm-toolchain.cmake)
file(GLOB_RECURSE sources CONFIGURE_DEPENDS src/*.c src/*.cpp)
add_library(beatsaverplusplus SHARED ${sources})
target_include_directories(beatsaverplusplus PRIVATE include shared)
target_compile_definitions(beatsaverplusplus PRIVATE MOD_ID="${PACKAGE_ID}" VERSION="${PACKAGE_VERSION}" UNITY_2021)
target_compile_options(beatsaverplusplus PRIVATE -frtti -fexceptions -Wno-invalid-offsetof)
target_link_options(beatsaverplusplus PRIVATE -Wl,--exclude-libs,ALL -Wl,--no-undefined)
set_target_properties(beatsaverplusplus PROPERTIES
    INTERPROCEDURAL_OPTIMIZATION_RELEASE ON
    INTERPROCEDURAL_OPTIMIZATION_RELWITHDEBINFO ON
    INTERPROCEDURAL_OPTIMIZATION_MINSIZEREL ON
)
target_link_libraries(beatsaverplusplus PRIVATE log z)
qpm_apply_toolchain(beatsaverplusplus)

add_custom_command(TARGET beatsaverplusplus POST_BUILD
    COMMAND ${CMAKE_COMMAND} -E make_directory "$<TARGET_FILE_DIR:beatsaverplusplus>/debug"
    COMMAND ${CMAKE_COMMAND} -E copy "$<TARGET_FILE:beatsaverplusplus>" "$<TARGET_FILE_DIR:beatsaverplusplus>/debug/"
    COMMAND "${CMAKE_STRIP}" --strip-all "$<TARGET_FILE:beatsaverplusplus>"
    VERBATIM
)
