cmake_minimum_required(VERSION 3.16)
project(imgui)

# Compile all .cpp files in the current directory
file(GLOB IMGUI_SOURCES "*.cpp")

# Create the actual library
add_library(imgui ${IMGUI_SOURCES})

# Include directories
target_include_directories(imgui PUBLIC "${CMAKE_CURRENT_SOURCE_DIR}")

# If using ImGui-SFML, add the static definition
if(WIN32 AND EXISTS "${CMAKE_CURRENT_SOURCE_DIR}/imgui-SFML.cpp")
    target_compile_definitions(imgui PUBLIC SFML_STATIC)
endif()

# imgui-SFML needs the SFML headers/libs; on Linux these come from the system
if(NOT WIN32)
    target_link_libraries(imgui PUBLIC sfml-graphics sfml-window sfml-system GL)
endif()