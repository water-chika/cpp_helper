cmake_minimum_required(VERSION 4.0)

# The header carries __device__ __host__ annotations, so it is compiled as HIP
# where a HIP toolchain is available. On Windows there is none: the annotations
# are defined away in the header and this stays a plain C++ interface library.
if(WIN32)
    project(cpp_helper LANGUAGES CXX)
else()
    project(cpp_helper LANGUAGES HIP)
endif()

add_library(cpp_helper INTERFACE
    cpp_helper.hpp
)
target_include_directories(cpp_helper INTERFACE ${CMAKE_CURRENT_SOURCE_DIR})
target_compile_features(cpp_helper INTERFACE cxx_std_20)

if(NOT WIN32)
    if (NOT TARGET hip::device)
        find_package(hip REQUIRED)
        set(CACHE{CMAKE_CXX_COMPILER} TYPE FILEPATH FORCE VALUE "${CMAKE_HIP_COMPILER}")
    endif()

    target_link_libraries(cpp_helper INTERFACE hip::host hip::device)
endif()

add_executable(cpp_helper_test
    main.cpp)

target_link_libraries(cpp_helper_test PUBLIC cpp_helper)
