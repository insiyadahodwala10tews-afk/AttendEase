cmake_minimum_required(VERSION 3.20)

project(HelloVsCMake LANGUAGES CXX)

# Require C++17
set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

# Enable folders for better organization in Visual Studio
set_property(GLOBAL PROPERTY USE_FOLDERS ON)

# Main executable
add_executable(hello_vscmake
	src/main.cpp
)

# Organize source files into folders (helps VS Solution view)
source_group(TREE ${CMAKE_CURRENT_SOURCE_DIR}/src PREFIX "Source Files" FILES src/main.cpp)

# Simple test target
add_executable(hello_tests
	tests/hello_tests.cpp
)
source_group(TREE ${CMAKE_CURRENT_SOURCE_DIR}/tests PREFIX "Test Files" FILES tests/hello_tests.cpp)

# Basic test that just runs the binary; integrate with CTest
include(CTest)
if (BUILD_TESTING)
	add_test(NAME run_hello COMMAND hello_vscmake)
endif()