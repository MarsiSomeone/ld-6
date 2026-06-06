cmake_minimum_required(VERSION 3.5)
project(solver VERSION 1.0.0)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_subdirectory(formatter_lib)
add_subdirectory(formatter_ex)
add_subdirectory(solver_lib)

add_subdirectory(hello_world_application)
add_subdirectory(solver_application)
include(InstallRequiredSystemLibraries)
include(CPack)

set(CPACK_PACKAGE_NAME "solver")
set(CPACK_PACKAGE_VERSION ${PROJECT_VERSION})
set(CPACK_PACKAGE_DESCRIPTION "Solver application for equations")
set(CPACK_PACKAGE_VENDOR "Your Name")
set(CPACK_PACKAGE_CONTACT "your.email@example.com")


set(CPACK_DEBIAN_PACKAGE_ARCHITECTURE "amd64")
set(CPACK_DEBIAN_PACKAGE_DEPENDS "libc6, libstdc++6")
set(CPACK_DEBIAN_PACKAGE_MAINTAINER "Your Name <your.email@example.com>")

set(CPACK_PACKAGE_DIRECTORY "${CMAKE_BINARY_DIR}/packages")

set(CPACK_RPM_PACKAGE_ARCHITECTURE "x86_64")
set(CPACK_RPM_PACKAGE_REQUIRES "libc.so.6, libstdc++.so.6")

set(CPACK_WIX_UPGRADE_GUID "YOUR-GUID-HERE")


if(APPLE)
    set(CPACK_GENERATOR "DragNDrop")
elseif(WIN32)
    set(CPACK_GENERATOR "WIX")
else()
    set(CPACK_GENERATOR "DEB;RPM")
endif()

cpack_add_component(solver 
    DISPLAY_NAME "Solver Application" 
    DESCRIPTION "Main solver executable"
    REQUIRED
)

cpack_add_component(solver_lib 
    DISPLAY_NAME "Solver Library" 
    DESCRIPTION "Shared library for solving equations"
)

cpack_add_component(formatter_lib 
    DISPLAY_NAME "Formatter Library" 
    DESCRIPTION "Basic formatting library"
)

cpack_add_component(formatter_ex 
    DISPLAY_NAME "Extended Formatter" 
    DESCRIPTION "Extended formatting library"
)

install(TARGETS solver
    RUNTIME DESTINATION bin
    COMPONENT solver
)

install(TARGETS solver
    EXPORT solver_lib
    RUNTIME DESTINATION bin
    LIBRARY DESTINATION lib
    ARCHIVE DESTINATION lib
    COMPONENT solver_lib
)

install(TARGETS formatter
    RUNTIME DESTINATION bin
    LIBRARY DESTINATION lib
    ARCHIVE DESTINATION lib
    COMPONENT formatter_lib
)

install(TARGETS formatter_ex
    RUNTIME DESTINATION bin
    LIBRARY DESTINATION lib
    ARCHIVE DESTINATION lib
    COMPONENT formatter_ex
)
