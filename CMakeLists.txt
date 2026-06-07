cmake_minimum_required(VERSION 3.5)
project(solver VERSION 1.0.0 LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_subdirectory(formatter_lib)
add_subdirectory(formatter_ex)
add_subdirectory(solver_lib)
add_subdirectory(hello_world_application)
add_subdirectory(solver_application)


set(CPACK_PACKAGE_CONTACT "your.email@example.com" CACHE STRING "Contact" FORCE)
set(CPACK_DEBIAN_PACKAGE_MAINTAINER "Your Name <your.email@example.com>" CACHE STRING "Maintainer" FORCE)
set(CPACK_DEBIAN_PACKAGE_DEPENDS "libc6, libstdc++6" CACHE STRING "Depends" FORCE)

include(InstallRequiredSystemLibraries)
include(CPack)

set(CPACK_PACKAGE_NAME "solver")
set(CPACK_PACKAGE_VERSION ${PROJECT_VERSION})
set(CPACK_PACKAGE_DESCRIPTION_SUMMARY "Solver application for equations")
set(CPACK_PACKAGE_DESCRIPTION "Solver application for solving mathematical equations")
set(CPACK_PACKAGE_VENDOR "Your Name")
set(CPACK_PACKAGE_CONTACT "your.email@example.com")
set(CPACK_PACKAGE_DIRECTORY "${CMAKE_BINARY_DIR}/packages")

set(CPACK_DEBIAN_PACKAGE_ARCHITECTURE "amd64")
set(CPACK_DEBIAN_PACKAGE_DEPENDS "libc6, libstdc++6")
set(CPACK_DEBIAN_PACKAGE_MAINTAINER "Your Name <your.email@example.com>")

set(CPACK_RPM_PACKAGE_ARCHITECTURE "x86_64")
set(CPACK_RPM_PACKAGE_REQUIRES "libc.so.6, libstdc++.so.6")

set(CPACK_WIX_UPGRADE_GUID "12345678-1234-1234-1234-123456789012")

if(APPLE)
    set(CPACK_GENERATOR "DragNDrop;ZIP")
elseif(WIN32)
    set(CPACK_GENERATOR "WIX;ZIP")
else()
    set(CPACK_GENERATOR "DEB;RPM;TGZ")
endif()

install(TARGETS equation
    RUNTIME DESTINATION bin
)

install(TARGETS solver formatter formatter_ex
    RUNTIME DESTINATION bin
    LIBRARY DESTINATION lib
    ARCHIVE DESTINATION lib
)
