cmake_minimum_required(VERSION 4.2.3)
project(Sample
    VERSION 0.0.1
    LANGUAGES CXX
)

set(BUILD_SHARED_LIBS OFF)
add_subdirectory("${CMAKE_SOURCE_DIR}/SDL" EXCLUDE_FROM_ALL)

add_executable(Sample)
set_target_properties(Sample PROPERTIES
  RUNTIME_OUTPUT_DIRECTORY "${CMAKE_CURRENT_SOURCE_DIR}/public"
  RUNTIME_OUTPUT_NAME "index"
  SUFFIX ".html"
)

target_compile_options(Sample PRIVATE -Wall -O2)
target_compile_features(Sample PRIVATE cxx_std_23)
target_link_options(Sample PRIVATE
  --shell-file=${CMAKE_CURRENT_SOURCE_DIR}/shell_template.html
  -sEXPORT_ES6 -sMODULARIZE -sEXPORT_NAME="Sample"
  -sENVIRONMENT=['web']
  -sEXIT_RUNTIME=1
  -flto
)

target_sources(Sample PRIVATE main.cpp)
target_link_libraries(Sample PRIVATE SDL3::SDL3)
set_target_properties(Sample PROPERTIES
  LINK_DEPENDS "${CMAKE_CURRENT_SOURCE_DIR}/shell_template.html"
)
add_custom_target(
  LinkFiles ALL
  COMMAND ${CMAKE_COMMAND} -E copy_if_different
    "${CMAKE_CURRENT_SOURCE_DIR}/style.css"
    "$<TARGET_FILE_DIR:Sample>"
  DEPENDS "${CMAKE_CURRENT_SOURCE_DIR}/style.css"
  VERBATIM
)
add_dependencies(Sample LinkFiles)
