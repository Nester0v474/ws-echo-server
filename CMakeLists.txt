cmake_minimum_required(VERSION 3.16)
project(ws_echo_server VERSION 1.0.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS OFF)

find_package(Boost 1.74 REQUIRED COMPONENTS system)

add_executable(ws_echo_server src/main.cpp)
target_include_directories(ws_echo_server PRIVATE ${Boost_INCLUDE_DIRS})
target_link_libraries(ws_echo_server PRIVATE Boost::system)

if(UNIX AND NOT APPLE)
    target_link_libraries(ws_echo_server PRIVATE pthread)
endif()

install(TARGETS ws_echo_server RUNTIME DESTINATION bin)
install(FILES systemd/ws-echo-server.service DESTINATION lib/systemd/system)
