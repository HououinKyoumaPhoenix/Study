cmake_minimum_required(VERSION 3.28)

project(Study
    VERSION 1.0.0
    DESCRIPTION "Workspace for C/C++ homework and courses"
    LANGUAGES C CXX
)

set(CMAKE_CXX_EXTENSIONS OFF)
set(CMAKE_C_EXTENSIONS OFF)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

if(CMAKE_CXX_COMPILER_ID MATCHES "GNU|Clang")
    set(CMAKE_CXX_STANDARD 26)
    add_compile_options(-Wall -Wextra -Wpedantic)
elseif(MSVC)
    set(CMAKE_CXX_STANDARD 23)
endif()

if(CMAKE_C_COMPILER_ID MATCHES "GNU|Clang")
    set(CMAKE_C_STANDARD 23)
    add_compile_options(-Wall -Wextra -Wpedantic)
endif()

enable_testing()
add_subdirectory(sandbox)
