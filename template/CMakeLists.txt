cmake_minimum_required(VERSION 4.1)
project({{ project_name }} VERSION 0.1.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 23)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

include(FetchContent)
FetchContent_Declare(
        clegmed
        URL https://github.com/jexxa-projects/CLegMed/archive/refs/tags/v0.1.8.tar.gz
        # in case of using a specific main-version uncomment 2 lines below and out-comment URL statement above
        #GIT_REPOSITORY https://github.com/jexxa-projects/CLegMed
        #GIT_TAG main
)
FetchContent_MakeAvailable(clegmed)

# Anwendung definieren
add_executable({{ project_name }} src/main.cpp)
target_link_libraries({{ project_name }} PRIVATE clegmed::core)

target_compile_definitions({{ project_name }} PRIVATE
        CLEGMED_APP_NAME="${PROJECT_NAME}"
        CLEGMED_APP_VERSION="${PROJECT_VERSION}"
)


# Voll-statisches Linken für das schlanke Docker Scratch-Image (nur unter Linux)
if((CMAKE_CXX_COMPILER_ID STREQUAL "GNU" OR CMAKE_CXX_COMPILER_ID STREQUAL "Clang") AND NOT APPLE)
    target_link_options({{ project_name }} PRIVATE -static)
endif()

## Testing
enable_testing()

# Include GoogleTest via FetchContent
include(FetchContent)
FetchContent_Declare(
        googletest
        GIT_REPOSITORY https://github.com/google/googletest.git
        GIT_TAG        v1.17.0 # Secure, reproducible release tag for production
)
FetchContent_MakeAvailable(googletest)
include(GoogleTest)


# Create Test-Executable
add_executable(clegmed_template_tests tests/main_test.cpp)
gtest_discover_tests(clegmed_template_tests)
target_link_libraries(clegmed_template_tests
        PRIVATE
        gtest_main
        clegmed::core::base
        clegmed::plugins
        clegmed::utils
)
