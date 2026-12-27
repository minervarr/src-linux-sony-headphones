cmake_minimum_required(VERSION 3.16)
project(sonyLinux C)
set(CMAKE_C_STANDARD 11)
# The portable core is src_SonyHeadphones, a submodule of this repository. A consumer that already added it (target
# sonyCore) is respected; SONY_CORE_DIR overrides the checkout.
set(SONY_CORE_DIR "${CMAKE_CURRENT_LIST_DIR}/src_SonyHeadphones" CACHE PATH "Folder src_SonyHeadphones")
if(NOT TARGET sonyCore)
  add_subdirectory(${SONY_CORE_DIR} sonyCore)
endif()
add_library(sonyLinux STATIC src/sony_linux.c)
target_include_directories(sonyLinux PUBLIC include)
target_link_libraries(sonyLinux PUBLIC sonyCore)
target_compile_options(sonyLinux PRIVATE -Wall -Wextra -Wpedantic -Werror)
