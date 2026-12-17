# Standalone CMake build descriptor for Monitor_KRS (Monitor_Base.dll)
cmake_minimum_required(VERSION 3.20)
project(Monitor_Base LANGUAGES CXX)
set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

set(QA_SDK_INCLUDE "${CMAKE_CURRENT_LIST_DIR}/../../../sdk/include" CACHE PATH "Q_A Kernel Plugin SDK include root")
set(QA_KERNEL_LIB_DIR "${CMAKE_CURRENT_LIST_DIR}/../../../../Q_A/x64/Debug" CACHE PATH "Directory containing compiled Q_A kernel .lib import libraries")

set(PLUGIN_SRCS
    Monitor.cpp
    MonitorKRSData.cpp
    MonitorTest.cpp
)

add_library(Monitor_Base SHARED ${PLUGIN_SRCS})
target_include_directories(Monitor_Base PRIVATE
    "${CMAKE_CURRENT_LIST_DIR}"
    "${QA_SDK_INCLUDE}"
)
target_link_directories(Monitor_Base PRIVATE "${QA_KERNEL_LIB_DIR}")
