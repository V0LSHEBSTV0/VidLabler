cmake_minimum_required(VERSION 3.16)
project(main)

set(CMAKE_RUNTIME_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/$<CONFIGURATION>")
set(CMAKE_LIBRARY_OUTPUT_DIRECTORY "${CMAKE_BINARY_DIR}/$<CONFIGURATION>")

add_subdirectory(vendored/SDL EXCLUDE_FROM_ALL)

add_executable(main WIN32 main.c)

target_link_libraries(main PRIVATE SDL3::SDL3)
target_include_directories(main PRIVATE vendored/SDL)
target_include_directories(main PRIVATE vendored/nuklear)