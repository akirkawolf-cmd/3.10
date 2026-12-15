cmake_minimum_required(VERSION 3.16)
project(figures CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_executable(figures
    main.cpp
    triangle.cpp
    right_triangle.cpp
    isosceles_triangle.cpp
    equilateral_triangle.cpp
    quadrilateral.cpp
    rectangle.cpp
    square.cpp
    parallelogram.cpp
    rhombus.cpp
)