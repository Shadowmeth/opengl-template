cmake_minimum_required(VERSION 3.14)
project(learnopengl LANGUAGES C CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Handy for clangd / LSP setups
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

# ---------------------------------------------------------------------------
# GLFW 3.3 — prefer a system-installed copy, otherwise fetch and build it
# ---------------------------------------------------------------------------
find_package(glfw3 3.3 QUIET)

if(glfw3_FOUND)
    message(STATUS "Using system GLFW (found version ${glfw3_VERSION})")
else()
    message(STATUS "System GLFW >= 3.3 not found — fetching GLFW 3.3.8 via FetchContent")
    include(FetchContent)

    # Don't build things we don't need
    set(GLFW_BUILD_DOCS     OFF CACHE BOOL "" FORCE)
    set(GLFW_BUILD_TESTS    OFF CACHE BOOL "" FORCE)
    set(GLFW_BUILD_EXAMPLES OFF CACHE BOOL "" FORCE)
    set(GLFW_INSTALL        OFF CACHE BOOL "" FORCE)

    FetchContent_Declare(
        glfw
        GIT_REPOSITORY https://github.com/glfw/glfw.git
        GIT_TAG        3.3.8            # newest tag on the 3.3 branch
        GIT_SHALLOW    TRUE
    )
    FetchContent_MakeAvailable(glfw)
endif()

# ---------------------------------------------------------------------------
# GLAD — OpenGL 3.3 core loader, pre-generated and vendored in external/glad
# (same loader learnopengl.com tells you to download from the glad web service)
# ---------------------------------------------------------------------------
add_library(glad STATIC external/glad/src/glad.c)
target_include_directories(glad PUBLIC external/glad/include)
# glad dlopens libGL at runtime on Linux
target_link_libraries(glad PUBLIC ${CMAKE_DL_LIBS})

# ---------------------------------------------------------------------------
# Lessons: every .cpp file in src/ becomes its own executable.
# Following along with learnopengl.com is then just:
#   1. create src/1_2_hello_triangle.cpp
#   2. re-run cmake (or just build — the glob is re-checked at configure time)
# ---------------------------------------------------------------------------
file(GLOB LESSON_SOURCES CONFIGURE_DEPENDS "${CMAKE_CURRENT_SOURCE_DIR}/src/*.cpp")

foreach(source ${LESSON_SOURCES})
    get_filename_component(lesson_name ${source} NAME_WE)
    add_executable(${lesson_name} ${source})
    target_link_libraries(${lesson_name} PRIVATE glad glfw)
    if(MSVC)
        target_compile_options(${lesson_name} PRIVATE /W4)
    else()
        target_compile_options(${lesson_name} PRIVATE -Wall -Wextra)
    endif()
endforeach()
