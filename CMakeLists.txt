cmake_minimum_required(VERSION 4.2.3)
project(SamplePage VERSION 0.0.1 LANGUAGES CXX)

set(BUILD_SHARED_LIBS OFF)
add_subdirectory("${CMAKE_SOURCE_DIR}/SDL" EXCLUDE_FROM_ALL)

add_executable(SamplePage)
set_target_properties(SamplePage PROPERTIES
  RUNTIME_OUTPUT_DIRECTORY "${CMAKE_CURRENT_SOURCE_DIR}/public"
  RUNTIME_OUTPUT_NAME "index" SUFFIX ".html"
)

target_compile_options(SamplePage PRIVATE -Wall -O2)
target_compile_features(SamplePage PRIVATE cxx_std_23)
target_link_options(SamplePage PRIVATE
  --shell-file=${CMAKE_CURRENT_SOURCE_DIR}/shell_template.html
  -sEXPORT_ES6 -sMODULARIZE -sEXPORT_NAME="Sample"
  -sENVIRONMENT=['web']
  -sEXIT_RUNTIME=1
  -flto
)

target_sources(SamplePage PRIVATE main.cpp)
target_link_libraries(SamplePage PRIVATE SDL3::SDL3)
set_target_properties(SamplePage PROPERTIES
  LINK_DEPENDS "${CMAKE_CURRENT_SOURCE_DIR}/shell_template.html"
)
