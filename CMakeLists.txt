cmake_minimum_required(VERSION 3.16)

# set the project name
project(TSDEMUX VERSION 0.1.0 LANGUAGES C)
include(GNUInstallDirs)

# lots of warnings and all warnings as errors
## add_compile_options(-Wall -Wextra )

file(GLOB_RECURSE SRC_LIST_C CONFIGURE_DEPENDS  "${PROJECT_SOURCE_DIR}/src/*.c" )

# define libraries
add_library (tsdemux ${SRC_LIST_C})
set_property(TARGET tsdemux PROPERTY C_STANDARD 99)

# define location for header files
target_include_directories(tsdemux PUBLIC
	$<BUILD_INTERFACE:${TSDEMUX_SOURCE_DIR}/src/>
        $<INSTALL_INTERFACE:include/>
)

#install library and cmake exports for others to find them
INSTALL(
        TARGETS tsdemux
        EXPORT libtsdemuxConfig #export for others to include
        ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR} #static if any goes to
        LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR} #shared if any goes to
        RUNTIME DESTINATION bin #windows location for binary
        INCLUDES DESTINATION include
)
#install header files as well
INSTALL (FILES ${TSDEMUX_SOURCE_DIR}/src/tsdemux.h DESTINATION include)

# This makes the project importable from the install directory
# Put config file in per-project dir (name MUST match), can also
# just go into <prefix>/cmake.
install(EXPORT libtsdemuxConfig DESTINATION share/libtsdemux/cmake)

# This makes the project importable from the build directory
export(TARGETS tsdemux FILE libtsdemuxConfig.cmake)

add_executable(tsinfo EXCLUDE_FROM_ALL examples/tsinfo.c)
target_link_libraries(tsinfo PUBLIC tsdemux)
