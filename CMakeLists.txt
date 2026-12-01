cmake_minimum_required(VERSION 3.20)

# Get the CPPEMBEDLIB_VERSION value and use it as a version
# This gets the string with the CPPEMBEDLIB_VERSION value from the header.
# This is so the maintainer doesn't actually need to update this manually.
file(STRINGS ${CMAKE_CURRENT_SOURCE_DIR}/include/cpp-embedlib/cpp-embedlib.h _raw_version_string REGEX "#define[ \t]+CPPEMBEDLIB_VERSION[ \t]+\"([0-9]+\\.[0-9]+\\.[0-9]+)\"")

# Extracts just the version string itself from the whole string contained in _raw_version_string
# since _raw_version_string would contain the entire line of code where it found the version string
string(REGEX MATCH "([0-9]+\\.?)+" _embedlib_version "${_raw_version_string}")

project(cpp-embedlib
    VERSION ${_embedlib_version}
    LANGUAGES CXX
    DESCRIPTION "A C++20 CMake library for embedding files and directories into binaries."
	HOMEPAGE_URL "https://github.com/yhirose/cpp-embedlib"
)

# Export the library version to the parent scope using an underscore-named variable
set(cpp_embedlib_VERSION "${cpp-embedlib_VERSION}" PARENT_SCOPE)

list(APPEND CMAKE_MODULE_PATH "${CMAKE_CURRENT_SOURCE_DIR}/cmake")
include(cpp-embedlib)

option(CPP_EMBEDLIB_BUILD_TESTS "Build tests" OFF)
option(CPP_EMBEDLIB_BUILD_E2E_TESTS "Build e2e tests (requires network for cpp-httplib)" OFF)
option(CPP_EMBEDLIB_BUILD_BENCHMARK "Build benchmarks" OFF)
option(CPP_EMBEDLIB_BUILD_EXAMPLES "Build examples" OFF)

if(CPP_EMBEDLIB_BUILD_TESTS OR CPP_EMBEDLIB_BUILD_E2E_TESTS)
    enable_testing()

    include(FetchContent)
    FetchContent_Declare(doctest
        GIT_REPOSITORY https://github.com/doctest/doctest
        GIT_TAG        v2.4.12
    )
    FetchContent_MakeAvailable(doctest)
endif()

if(CPP_EMBEDLIB_BUILD_TESTS)
    add_subdirectory(tests)
endif()

if(CPP_EMBEDLIB_BUILD_E2E_TESTS)
    add_subdirectory(tests/e2e)
endif()

if(CPP_EMBEDLIB_BUILD_BENCHMARK)
    add_subdirectory(benchmark)
endif()

if(CPP_EMBEDLIB_BUILD_EXAMPLES)
    # Build examples using local source (no FetchContent needed)
    cpp_embedlib_add(SiteAssets
        FOLDER ${CMAKE_CURRENT_SOURCE_DIR}/examples/traverse/site
        NAMESPACE Site
    )
    add_executable(traverse examples/traverse/main.cpp)
    target_link_libraries(traverse PRIVATE SiteAssets)
endif()
