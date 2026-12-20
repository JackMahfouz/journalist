cmake_minimum_required(VERSION 4.3)
project(journalist C)

set(CMAKE_C_STANDARD 23)

include_directories(include)

add_executable(journalist
        src/main.c
        include/journal.h
        src/journal.c
        src/journal.c
        src/journal.c
        lib/map.h
)
