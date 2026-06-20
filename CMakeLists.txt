cmake_minimum_required(VERSION 3.20)
project(RiscVSimulator VERSION 1.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

# Add include directories
include_directories(include)

# Find all source files
file(GLOB_RECURSE SOURCES "src/*.cpp")

# Exclude main from library if we plan to write tests (or just link everything to the executable)
# For now, we'll just build a single executable.
add_executable(${PROJECT_NAME} ${SOURCES})

# GTest (Optional, we will add later if needed)
# include(FetchContent)
# FetchContent_Declare(
#   googletest
#   GIT_REPOSITORY https://github.com/google/googletest.git
#   GIT_TAG        release-1.12.1
# )
# FetchContent_MakeAvailable(googletest)
