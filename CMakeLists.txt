# CMakeList.txt : CMake project for LowLatencyBuildingBlocks, include source and define
# project specific logic here.
#
cmake_minimum_required (VERSION 3.20)

# Enable Hot Reload for MSVC compilers if supported.
if (POLICY CMP0141)
  cmake_policy(SET CMP0141 NEW)
  set(CMAKE_MSVC_DEBUG_INFORMATION_FORMAT "$<IF:$<AND:$<C_COMPILER_ID:MSVC>,$<CXX_COMPILER_ID:MSVC>>,$<$<CONFIG:Debug,RelWithDebInfo>:EditAndContinue>,$<$<CONFIG:Debug,RelWithDebInfo>:ProgramDatabase>>")
endif()

project ("LowLatencyBuildingBlocks")

# Add source to this project's executable.
add_executable (LowLatencyBuildingBlocks "LowLatencyBuildingBlocks.cpp" "LowLatencyBuildingBlocks.h" "AdditionalMacros.cpp" "AdditionalMacros.hpp" "ThreadExample.cpp" "ThreadUtils.hpp")

set_target_properties(LowLatencyBuildingBlocks PROPERTIES
    CXX_STANDARD 23
    CXX_STANDARD_REQUIRED ON
    CXX_EXTENSIONS ON   # gnu++23, avoids hiding POSIX/GNU declarations
)

# TODO: Add tests and install targets if needed.
