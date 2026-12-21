cmake_minimum_required(VERSION 3.10)
project(MyProject)

include(FetchContent)
FetchContent_Declare(
  googletest
  URL https://github.com/google/googletest/archive/refs/heads/main.zip
)
FetchContent_MakeAvailable(googletest)

add_library(math_lib math.cpp)
add_executable(runTests test.cpp)
target_link_libraries(runTests math_lib gtest_main)