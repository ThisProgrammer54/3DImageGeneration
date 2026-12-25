cmake_minimum_required(VERSION 3.10)

# Standard-Build-Typ setzen (wirkt wie -DCMAKE_BUILD_TYPE=Release beim ersten Mal)
if(NOT CMAKE_BUILD_TYPE AND NOT CMAKE_CONFIGURATION_TYPES)
    set(CMAKE_BUILD_TYPE "Release" CACHE STRING "Build type" FORCE)
endif()

project(3DImageGeneration LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

find_package(OpenCV REQUIRED COMPONENTS core imgcodecs highgui)

file(GLOB_RECURSE LIB_SOURCES CONFIGURE_DEPENDS "src/*.cpp")
list(FILTER LIB_SOURCES EXCLUDE REGEX ".*/main\\.cpp$")

add_library(core_lib STATIC ${LIB_SOURCES})
target_include_directories(core_lib PUBLIC
    ${CMAKE_CURRENT_SOURCE_DIR}/include
    ${CMAKE_CURRENT_SOURCE_DIR}/include/eigen
)
target_link_libraries(core_lib PUBLIC ${OpenCV_LIBS})

target_compile_options(core_lib PRIVATE -Wall -Wextra -Wpedantic)
target_compile_options(core_lib PRIVATE $<$<CONFIG:Release>:-O3 -DNDEBUG>)


add_executable(main.exe src/main.cpp)
target_link_libraries(main.exe PRIVATE core_lib)

file(GLOB_RECURSE TEST_SOURCES CONFIGURE_DEPENDS "test/src/*.cpp")
if(TEST_SOURCES)
    add_executable(maintest ${TEST_SOURCES})
    target_link_libraries(maintest PRIVATE core_lib)
endif()
