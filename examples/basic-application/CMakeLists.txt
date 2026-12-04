cmake_minimum_required(VERSION 3.16)
project(AionBasicApplication CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

# Find the installed AionEngine package from Aion SDK 2.0.1
# (Use `find_package(AionEngine 2.0.1 CONFIG REQUIRED)` when version-pinning to 2.0.1+)
find_package(AionEngine CONFIG REQUIRED)

# Basic application executable
add_executable(basic-application main.cpp)

# Link against the public Aion::AionEngine target
target_link_libraries(basic-application PRIVATE Aion::AionEngine)

# Copy the 22 runtime shaders when building against the unified AionSDK/ root
if(NOT EMSCRIPTEN AND DEFINED AION_COMMON_DIR AND EXISTS "${AION_COMMON_DIR}/shaders")
    add_custom_command(
        TARGET basic-application POST_BUILD
        COMMAND ${CMAKE_COMMAND} -E make_directory "$<TARGET_FILE_DIR:basic-application>/assets/shaders"
        COMMAND ${CMAKE_COMMAND} -E copy_directory_if_different
            "${AION_COMMON_DIR}/shaders"
            "$<TARGET_FILE_DIR:basic-application>/assets/shaders"
        COMMENT "Copying Aion 2.0.1 runtime shaders to output assets directory..."
    )
endif()
