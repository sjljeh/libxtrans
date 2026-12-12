# CMake build for xtrans (libxtrans), coexisting alongside Autotools (configure.ac / Makefile.am).
#
# xtrans is a source-header library included directly by X.Org modules (such as libX11's xim_trans.c)
# via <X11/Xtrans/Xtrans.h> and <X11/Xtrans/transport.c>.
#
# Targets:
#   xtrans::xtrans    INTERFACE target exposing <X11/Xtrans/*> headers/sources and xtrans.pc compile defines
#                     (_DEFAULT_SOURCE, _BSD_SOURCE, HAS_FCHOWN, HAS_STICKY_DIR_BIT).
#
# Options:
#   XTRANS_INSTALL    Install headers, aclocal macro, pkg-config file, and CMake package
#                     (defaults to PROJECT_IS_TOP_LEVEL).

cmake_minimum_required(VERSION 3.27...4.3)

# Single source of truth for version: AC_INIT in configure.ac.
file(READ "${CMAKE_CURRENT_LIST_DIR}/configure.ac" _xtrans_configure_ac)
if(NOT _xtrans_configure_ac MATCHES "AC_INIT\\(\\[xtrans\\],[ \t\r\n]*\\[([0-9]+\\.[0-9]+\\.[0-9]+)\\]")
    message(FATAL_ERROR "Could not read xtrans version from configure.ac")
endif()
set(_xtrans_version "${CMAKE_MATCH_1}")
unset(_xtrans_configure_ac)

project(xtrans
    VERSION ${_xtrans_version}
    DESCRIPTION "Abstract network transport code for X"
    HOMEPAGE_URL "https://gitlab.freedesktop.org/xorg/lib/libxtrans"
    LANGUAGES C)

include(CheckFunctionExists)
include(CMakePackageConfigHelpers)
include(GNUInstallDirs)

option(XTRANS_INSTALL "Install xtrans headers, pkg-config file, and CMake package" ${PROJECT_IS_TOP_LEVEL})

check_function_exists(fchown XTRANS_HAVE_FCHOWN)

set(_xtrans_files
    Xtrans.h
    Xtrans.c
    Xtransint.h
    Xtranslcl.c
    Xtranssock.c
    Xtransutil.c
    transport.c)

# Stage under <build>/include/X11/Xtrans/ so add_subdirectory() consumers can #include <X11/Xtrans/...>.
foreach(_f IN LISTS _xtrans_files)
    configure_file(
        "${CMAKE_CURRENT_LIST_DIR}/${_f}"
        "${CMAKE_CURRENT_BINARY_DIR}/include/X11/Xtrans/${_f}"
        COPYONLY)
endforeach()

add_library(xtrans INTERFACE)
add_library(xtrans::xtrans ALIAS xtrans)

target_include_directories(xtrans INTERFACE
    "$<BUILD_INTERFACE:${CMAKE_CURRENT_BINARY_DIR}/include>"
    "$<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>")

set(_xtrans_defines _DEFAULT_SOURCE _BSD_SOURCE HAS_STICKY_DIR_BIT)
if(XTRANS_HAVE_FCHOWN)
    list(APPEND _xtrans_defines HAS_FCHOWN)
endif()
target_compile_definitions(xtrans INTERFACE ${_xtrans_defines})

set_target_properties(xtrans PROPERTIES
    EXPORT_NAME xtrans
    XTRANS_INCLUDE_DIR "${CMAKE_CURRENT_BINARY_DIR}/include")

if(NOT XTRANS_INSTALL)
    return()
endif()

install(FILES ${_xtrans_files}
        DESTINATION "${CMAKE_INSTALL_INCLUDEDIR}/X11/Xtrans")
install(FILES xtrans.m4
        DESTINATION "${CMAKE_INSTALL_DATADIR}/aclocal")

# xtrans.pc (mirrors Makefile.am / xtrans.pc.in)
block()
    set(prefix "${CMAKE_INSTALL_PREFIX}")
    if(IS_ABSOLUTE "${CMAKE_INSTALL_LIBDIR}")
        set(libdir "${CMAKE_INSTALL_LIBDIR}")
    else()
        set(libdir "\${prefix}/${CMAKE_INSTALL_LIBDIR}")
    endif()
    if(IS_ABSOLUTE "${CMAKE_INSTALL_INCLUDEDIR}")
        set(includedir "${CMAKE_INSTALL_INCLUDEDIR}")
    else()
        set(includedir "\${prefix}/${CMAKE_INSTALL_INCLUDEDIR}")
    endif()
    set(PACKAGE_VERSION "${PROJECT_VERSION}")
    if(XTRANS_HAVE_FCHOWN)
        set(fchown_define "-DHAS_FCHOWN")
    else()
        set(fchown_define "")
    endif()
    set(sticky_bit_define "-DHAS_STICKY_DIR_BIT")
    configure_file("${CMAKE_CURRENT_LIST_DIR}/xtrans.pc.in"
                   "${CMAKE_CURRENT_BINARY_DIR}/xtrans.pc"
                   @ONLY)
endblock()
install(FILES "${CMAKE_CURRENT_BINARY_DIR}/xtrans.pc"
        DESTINATION "${CMAKE_INSTALL_DATADIR}/pkgconfig")

set(_xtrans_package_dir "${CMAKE_INSTALL_LIBDIR}/cmake/xtrans")
install(TARGETS xtrans EXPORT xtransTargets)
install(EXPORT xtransTargets
        NAMESPACE xtrans::
        DESTINATION "${_xtrans_package_dir}")

configure_package_config_file(
    "${CMAKE_CURRENT_LIST_DIR}/cmake/xtransConfig.cmake.in"
    "${CMAKE_CURRENT_BINARY_DIR}/xtransConfig.cmake"
    INSTALL_DESTINATION "${_xtrans_package_dir}"
    PATH_VARS CMAKE_INSTALL_INCLUDEDIR)

write_basic_package_version_file(
    "${CMAKE_CURRENT_BINARY_DIR}/xtransConfigVersion.cmake"
    VERSION "${PROJECT_VERSION}"
    COMPATIBILITY SameMajorVersion)

install(FILES
    "${CMAKE_CURRENT_BINARY_DIR}/xtransConfig.cmake"
    "${CMAKE_CURRENT_BINARY_DIR}/xtransConfigVersion.cmake"
    DESTINATION "${_xtrans_package_dir}")
