# Standalone CMake build descriptor for ImGuiCore_KRS (ImGuiCore_Base.dll)
cmake_minimum_required(VERSION 3.20)
project(ImGuiCore_Base LANGUAGES CXX)
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

set(QA_SDK_INCLUDE "${CMAKE_CURRENT_LIST_DIR}/../../../sdk/include" CACHE PATH "Q_A Kernel Plugin SDK include root")
set(QA_KERNEL_LIB_DIR "${CMAKE_CURRENT_LIST_DIR}/../../../../Q_A/x64/Debug" CACHE PATH "Directory containing compiled Q_A kernel .lib import libraries")

set(PLUGIN_SRCS
    ImGuiCore.cpp
    ImGuiCoreBackend.cpp
    ImGuiCoreKRSData.cpp
)

file(GLOB IMGUI_VENDORED_SRCS "${CMAKE_CURRENT_LIST_DIR}/../../../sdk/third_party/imgui/*.cpp")
list(APPEND PLUGIN_SRCS ${IMGUI_VENDORED_SRCS})

add_library(ImGuiCore_Base SHARED ${PLUGIN_SRCS})
target_include_directories(ImGuiCore_Base PRIVATE
    "${CMAKE_CURRENT_LIST_DIR}"
    "${QA_SDK_INCLUDE}"
    "${CMAKE_CURRENT_LIST_DIR}/../../../sdk/third_party/imgui"
    "${CMAKE_CURRENT_LIST_DIR}/../../../sdk/third_party/imgui/backends"
    "${CMAKE_CURRENT_LIST_DIR}/../../../sdk/third_party/imgui/misc/cpp"
)
target_link_directories(ImGuiCore_Base PRIVATE "${QA_KERNEL_LIB_DIR}")
