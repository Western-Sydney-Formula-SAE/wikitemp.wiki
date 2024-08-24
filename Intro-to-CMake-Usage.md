
This guide shows how to use CMake in the context of the project.

# Pre-Requisites
1. [Install CMake](https://cmake.org/download/)

# Building a Non-Teensy/Arduino file
Every directory has a CMakeLists.txt file that tells CMake what the dependencies of a project are.

1.  The root directory's CMakeLists.txt has instructions for external libraries that fetch remotely.

```
include(FetchContent)

FetchContent_Declare(
  googletest  # Library Name
  GIT_REPOSITORY https://github.com/google/googletest.git
  GIT_TAG b514bdc898e2951020cbdca1304b75f5950d1f59 # Commit hash
)

FetchContent_MakeAvailable(googletest)
include(GoogleTest)
```
`FetchContent_Declare()` downloads content remotely and builds it along with your project. `FetchContent_MakeAvailable()` makes the library available for use in the project.

2.  The directories `src/` and `external/`'s CMakeLists.txt contain instructions for adding subdirectories.

```
add_subdirectory(CAN)
add_subdirectory(VCU)
```

3.  The child directories of `src/` and `external`'s CMakeLists.txt has declares the dependencies for each executable and library.

```
set(VCULib
    accelerator.cpp
    brake.cpp
    dashboard.cpp
    sensor_io.cpp
    sensor_safety.cpp
    teensy_safety.cpp
    vcu_safety.cpp
    vehicle_safety.cpp)

add_library(VCULib STATIC ${VCULib})
target_include_directories(VCULib PUBLIC ${CMAKE_CURRENT_SOURCE_DIR} )

add_executable(VCU main.cpp)
target_link_libraries(VCU VCULib)
```