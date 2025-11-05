cmake_minimum_required(VERSION 3.10)
project(SimpleProject LANGUAGES CXX)

add_library(math math/math.cpp)
target_include_directories(math PUBLIC math)

add_executable(app main.cpp)
target_link_libraries(app PRIVATE math)

