cmake_minimum_required(VERSION 3.20)

if(DEFINED ENV{MINGW_PACKAGE_PREFIX})
    # Install necessary dependencies.
    # Has to happen before the project declaration
    message(STATUS "Installing MSYS2 dependencies")
    execute_process(
        COMMAND pacman -Syuq --needed --noconfirm
        git base-devel
        $ENV{MINGW_PACKAGE_PREFIX}-toolchain
        $ENV{MINGW_PACKAGE_PREFIX}-go
        $ENV{MINGW_PACKAGE_PREFIX}-opus
        $ENV{MINGW_PACKAGE_PREFIX}-libsoxr
        $ENV{MINGW_PACKAGE_PREFIX}-vulkan-headers
        $ENV{MINGW_PACKAGE_PREFIX}-vulkan-loader
        $ENV{MINGW_PACKAGE_PREFIX}-shaderc
    )
endif()

# Setup version that will be displayed in the exe.
set(SKYEYE_VERSION devel)
find_package(Git)
if(Git_FOUND)
    execute_process(
        COMMAND ${GIT_EXECUTABLE} describe --tags
        OUTPUT_VARIABLE SKYEYE_VERSION
        RESULT_VARIABLE result
        ERROR_QUIET
        OUTPUT_STRIP_TRAILING_WHITESPACE
    )
endif()
message(STATUS "Version: ${SKYEYE_VERSION}")

project(SkyEye VERSION 1.4.4)


# Grab whispercpp dependency.
include(FetchContent)

FetchContent_Declare(
    whispercpp
    GIT_REPOSITORY https://github.com/ggml-org/whisper.cpp/
    GIT_TAG v1.7.6
)

set(CMAKE_STATIC_LIBRARY_PREFIX "lib" CACHE INTERNAL "")
set(GGML_STATIC ON CACHE INTERNAL "")
set(GGML_CUDA OFF CACHE INTERNAL "")
set(GGML_NATIVE OFF CACHE INTERNAL "")
set(GGML_AVX2 ON CACHE INTERNAL "")
set(BUILD_SHARED_LIBS OFF CACHE INTERNAL "")
set(GGML_CCACHE OFF CACHE INTERNAL "")
set(WHISPER_BUILD_TESTS OFF CACHE INTERNAL "")
set(WHISPER_BUILD_EXAMPLES OFF CACHE INTERNAL "")
set(WHISPER_BUILD_SERVER OFF CACHE INTERNAL "")
set(GGML_VULKAN ON CACHE INTERNAL "")


FetchContent_MakeAvailable(whispercpp)

if(DEFINED ENV{MINGW_PACKAGE_PREFIX})
    # Fixup prefix for ggml libraries targets under MSYS.
    set_target_properties(ggml ggml-cpu ggml-base ggml-vulkan PROPERTIES PREFIX lib)
endif()

find_package(PkgConfig REQUIRED)
pkg_search_module(OPUS REQUIRED opus)
pkg_search_module(SOXR REQUIRED soxr)
find_package(Vulkan REQUIRED)

set(SKYEYE_BIN skyeye${CMAKE_EXECUTABLE_SUFFIX})

add_custom_target(generate
    ${CMAKE_COMMAND} -E env CGO_ENABLED=1
    go generate ./...
    WORKING_DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR}
)

# Hande build external libraries list.
set(CGO_EXTLIBS ggml ggml-cpu ggml-vulkan ggml-base)
list(TRANSFORM CGO_EXTLIBS APPEND ">")
list(TRANSFORM CGO_EXTLIBS PREPEND "$<TARGET_LINKER_FILE_BASE_NAME:")
list(APPEND CGO_EXTLIBS ${OPUS_STATIC_LIBRARIES} vulkan-1.dll stdc++ stdc++fs)
list(TRANSFORM CGO_EXTLIBS PREPEND -l)


add_custom_command(
    OUTPUT ${SKYEYE_BIN}
    COMMAND 
        ${CMAKE_COMMAND} -E env CGO_ENABLED=1 CGO_CFLAGS="-I$<JOIN:$<TARGET_PROPERTY:whisper,INTERFACE_INCLUDE_DIRECTORIES>, -I>"
        go build -tags nolibopusfile -ldflags="-X main.Version=${SKYEYE_VERSION} -linkmode external -extldflags '-L $<TARGET_FILE_DIR:whisper> -L $<TARGET_FILE_DIR:ggml> -L $<TARGET_FILE_DIR:ggml-vulkan> ${CGO_EXTLIBS} -static'" ./cmd/skyeye
    DEPENDS whisper generate
    WORKING_DIRECTORY ${CMAKE_CURRENT_SOURCE_DIR}
)

add_custom_target(skyeye.bin ALL DEPENDS ${SKYEYE_BIN})
