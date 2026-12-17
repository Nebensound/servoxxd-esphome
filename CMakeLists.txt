# Host build of the ServoXXD unit tests: the component's C++ sources, built
# against the ESPHome mocks in tests/unit/esphome, and one CTest test per test
# program. The firmware itself is built by ESPHome, not by this project.
#
#   cmake -S . -B build
#   cmake --build build
#   ctest --test-dir build --output-on-failure
#
# Compiler flags such as sanitizers or coverage come from the command line
# (CMAKE_CXX_FLAGS); this file adds only the language standard, the warnings
# and the definitions each program needs.
cmake_minimum_required(VERSION 3.20)
project(servoxxd_host_tests LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

enable_testing()

set(COMPONENT_DIR ${CMAKE_CURRENT_SOURCE_DIR}/components/servoxxd/stepper)
set(UNIT_DIR ${CMAKE_CURRENT_SOURCE_DIR}/tests/unit)

# The component's sources and the one mock with a source file of its own.
set(COMPONENT_SOURCES
    ${COMPONENT_DIR}/servoxxd.cpp
    ${COMPONENT_DIR}/servoxxd_acceleration.cpp
    ${COMPONENT_DIR}/servoxxd_command_decoder.cpp
    ${COMPONENT_DIR}/servoxxd_command_queue.cpp
    ${COMPONENT_DIR}/servoxxd_modbus.cpp
    ${COMPONENT_DIR}/servoxxd_position.cpp
    ${COMPONENT_DIR}/servoxxd_speed.cpp
    ${COMPONENT_DIR}/servoxxd_stepper_engine.cpp
    ${UNIT_DIR}/esphome/core/hal.cpp)

# The include paths the sources and tests use: the repository root, the mocks
# (as "esphome/..."), and the component folder.
function(servoxxd_configure target)
  target_include_directories(${target} PUBLIC ${CMAKE_CURRENT_SOURCE_DIR} ${UNIT_DIR} ${COMPONENT_DIR})
  if(CMAKE_CXX_COMPILER_ID MATCHES "GNU|Clang")
    target_compile_options(${target} PRIVATE -Wall -Wextra)
  endif()
endfunction()

# The component as the tests link it. A static library lets each program take
# only the objects it needs, as the firmware does.
add_library(servoxxd STATIC ${COMPONENT_SOURCES})
servoxxd_configure(servoxxd)

# The same sources with every log level compiled in and printf formats checked
# as errors, for test_logging.
add_library(servoxxd_logging STATIC ${COMPONENT_SOURCES})
servoxxd_configure(servoxxd_logging)
target_compile_definitions(servoxxd_logging PUBLIC SERVOXXD_TEST_LOGGING)
target_compile_options(servoxxd_logging PUBLIC -Werror=format)

set(TESTS
    test_acceleration
    test_command
    test_command_decoder
    test_command_factory
    test_command_queue
    test_microstepping
    test_modbus
    test_position
    test_public_header
    test_speed
    test_stepper_engine)

foreach(name IN LISTS TESTS)
  add_executable(${name} ${UNIT_DIR}/${name}.cpp)
  servoxxd_configure(${name})
  target_link_libraries(${name} PRIVATE servoxxd)
  add_test(NAME ${name} COMMAND ${name})
endforeach()

add_executable(test_logging ${UNIT_DIR}/test_logging.cpp)
servoxxd_configure(test_logging)
target_link_libraries(test_logging PRIVATE servoxxd_logging)
add_test(NAME test_logging COMMAND test_logging)

# Negative controls: no log level may accept a printf argument that does not
# match its format, or test_logging could pass with format checking lost.
# Each snippet must fail to compile; one that compiles stops the configuration.
include(CheckCXXSourceCompiles)
set(CMAKE_TRY_COMPILE_TARGET_TYPE STATIC_LIBRARY)
set(CMAKE_REQUIRED_INCLUDES ${UNIT_DIR})
set(CMAKE_REQUIRED_DEFINITIONS -DSERVOXXD_TEST_LOGGING)
set(CMAKE_REQUIRED_FLAGS -Werror=format)
set(CMAKE_REQUIRED_QUIET ON)
foreach(level E W I CONFIG D V VV)
  set(result SERVOXXD_LOG${level}_ACCEPTS_MISMATCHED_FORMAT)
  unset(${result} CACHE)
  check_cxx_source_compiles(
    "#include \"esphome/core/log.h\"\nvoid check() { ESP_LOG${level}(\"test\", \"%d\", 1.5); }" ${result})
  if(${result})
    message(FATAL_ERROR "ESP_LOG${level} accepted an invalid printf argument")
  endif()
endforeach()
unset(CMAKE_TRY_COMPILE_TARGET_TYPE)
unset(CMAKE_REQUIRED_INCLUDES)
unset(CMAKE_REQUIRED_DEFINITIONS)
unset(CMAKE_REQUIRED_FLAGS)
unset(CMAKE_REQUIRED_QUIET)
message(STATUS "All log levels reject invalid printf arguments")
