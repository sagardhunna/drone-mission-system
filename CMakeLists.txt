cmake_minimum_required(VERSION 3.15)
project(drone_mission_system)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
add_compile_options(-Wall -Wextra)

find_package(MAVSDK REQUIRED)

add_executable(mission src/main.cpp)
target_link_libraries(mission MAVSDK::mavsdk)