cmake_minimum_required(VERSION 3.16)

project(slre LANGUAGES C)

include(CTest)

add_library(slre slre.c)
add_library(slre::slre ALIAS slre)

target_include_directories(slre
  PUBLIC
    $<BUILD_INTERFACE:${CMAKE_CURRENT_SOURCE_DIR}>
)

set_target_properties(slre PROPERTIES
  C_STANDARD 90
  C_STANDARD_REQUIRED ON
  C_EXTENSIONS OFF
)

if(BUILD_TESTING)
  add_executable(slre_unit_test unit_test.c)
  target_link_libraries(slre_unit_test PRIVATE slre)

  add_test(NAME slre.unit_test COMMAND slre_unit_test)
endif()