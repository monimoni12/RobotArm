cmake_minimum_required (VERSION 3.0)
cmake_policy(VERSION 3.0)

project(RobotArm)

set(CMAKE_CXX_STANDARD 17) # this does nothing for MSVC, use target_compile_options below
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_CXX_EXTENSIONS ON)

IF(NOT CMAKE_BUILD_TYPE)
  SET(CMAKE_BUILD_TYPE Debug CACHE STRING "Choose the type of build (Debug or Release)" FORCE)
ENDIF(NOT CMAKE_BUILD_TYPE)

set(CMAKE_MODULE_PATH ${CMAKE_MODULE_PATH} "${CMAKE_SOURCE_DIR}/cmake/modules/")

if(WIN32)
	set(CMAKE_RUNTIME_OUTPUT_DIRECTORY ${CMAKE_SOURCE_DIR}/bin)
endif(WIN32)

link_directories(${CMAKE_SOURCE_DIR}/lib)

# find the required packages
find_package(GLM REQUIRED)
message(STATUS "GLM included at ${GLM_INCLUDE_DIR}")
find_package(GLFW3 REQUIRED)
message(STATUS "Found GLFW3 in ${GLFW3_INCLUDE_DIR}")
find_package(ASSIMP REQUIRED)
message(STATUS "Found ASSIMP in ${ASSIMP_INCLUDE_DIR}")

# ================================================================
# RobotArm: single executable
# ================================================================

# Header roots
# - We vendor headers under includes/: glad/, GLFW/, glm/, robotarm/, assimp/, and stb_image.h
# - *_INCLUDE_DIR variables are provided by our Find modules. The first line alone would usually be enough.
include_directories(
  ${CMAKE_SOURCE_DIR}/includes
  ${GLFW3_INCLUDE_DIR}
  ${GLM_INCLUDE_DIR}
  ${ASSIMP_INCLUDE_DIR}
)

# Sources
set(APP_SOURCES
  src/RobotArm.cpp
)

# Add GLAD implementation if present (only one of these paths should exist)
if(EXISTS "${CMAKE_SOURCE_DIR}/src/glad.c")
  list(APPEND APP_SOURCES src/glad.c)
endif()

# Create executable
add_executable(RobotArm ${APP_SOURCES})

# Link - use variables exported by Find modules
# - ${GLFW3_LIBRARY} and ${ASSIMP_LIBRARY} should point to libs under lib/
target_link_libraries(RobotArm PRIVATE
  opengl32
  ${GLFW3_LIBRARY}
  ${ASSIMP_LIBRARY}
)

# Output folders and VS debugger working directory
set_target_properties(RobotArm PROPERTIES
  RUNTIME_OUTPUT_DIRECTORY         "${CMAKE_SOURCE_DIR}/bin"
  RUNTIME_OUTPUT_DIRECTORY_DEBUG   "${CMAKE_SOURCE_DIR}/bin/Debug"
  RUNTIME_OUTPUT_DIRECTORY_RELEASE "${CMAKE_SOURCE_DIR}/bin/Release"
  VS_DEBUGGER_WORKING_DIRECTORY    "$<TARGET_FILE_DIR:RobotArm>"
)

# Post-build: copy shaders/assets/DLLs next to the executable
file(GLOB RUNTIME_DLLS "${CMAKE_SOURCE_DIR}/dlls/*.dll")
if(RUNTIME_DLLS)
  add_custom_command(TARGET RobotArm POST_BUILD
    COMMAND ${CMAKE_COMMAND} -E make_directory "$<TARGET_FILE_DIR:RobotArm>/assets"
    COMMAND ${CMAKE_COMMAND} -E make_directory "$<TARGET_FILE_DIR:RobotArm>/shaders"
    COMMAND ${CMAKE_COMMAND} -E copy_directory "${CMAKE_SOURCE_DIR}/assets"  "$<TARGET_FILE_DIR:RobotArm>/assets"
    COMMAND ${CMAKE_COMMAND} -E copy_directory "${CMAKE_SOURCE_DIR}/shaders" "$<TARGET_FILE_DIR:RobotArm>/shaders"
    COMMAND ${CMAKE_COMMAND} -E copy_if_different ${RUNTIME_DLLS} "$<TARGET_FILE_DIR:RobotArm>"
    COMMAND_EXPAND_LISTS                 # ← 리스트(여러 DLL)를 안전하게 펼치기
  )
else()
  add_custom_command(TARGET RobotArm POST_BUILD
    COMMAND ${CMAKE_COMMAND} -E make_directory "$<TARGET_FILE_DIR:RobotArm>/assets"
    COMMAND ${CMAKE_COMMAND} -E make_directory "$<TARGET_FILE_DIR:RobotArm>/shaders"
    COMMAND ${CMAKE_COMMAND} -E copy_directory "${CMAKE_SOURCE_DIR}/assets"  "$<TARGET_FILE_DIR:RobotArm>/assets"
    COMMAND ${CMAKE_COMMAND} -E copy_directory "${CMAKE_SOURCE_DIR}/shaders" "$<TARGET_FILE_DIR:RobotArm>/shaders"
  )
endif()

# MSVC: parallel build and C++17
if(MSVC)
  target_compile_options(RobotArm PRIVATE /std:c++17 /MP)
  # target_link_options(RobotArm PUBLIC /ignore:4099)
endif()