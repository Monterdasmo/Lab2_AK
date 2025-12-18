cmake_minimum_required(VERSION 3.10)

project(CalculatorProject LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_STANDARD_REQUIRED True)

add_library(calculator STATIC
    calculator.cpp
    calculator.h
)

target_include_directories(calculator PUBLIC
    ${CMAKE_CURRENT_SOURCE_DIR}
)

add_executable(my_app
    main.cpp
)

target_link_libraries(my_app PRIVATE calculator)
