# emerge - Another interface over GNU patch.
cmake_minimum_required(VERSION 3.16)

if(NOT DEFINED XEMACS_PKG_INSTALL_PREFIX)
  project(xemacs-pkg-emerge VERSION 1.13 LANGUAGES NONE)
  list(APPEND CMAKE_MODULE_PATH "${CMAKE_CURRENT_SOURCE_DIR}/../../cmake")
  find_package(XEmacs REQUIRED)
  include(XEmacsPackage)
  set(XEMACS_PKG_INSTALL_PREFIX "share/xemacs/xemacs-packages")
  set(XEMACS_PKG_SOURCE_DIR_emerge "${CMAKE_CURRENT_SOURCE_DIR}" CACHE INTERNAL "")
endif()

xemacs_add_package(
  NAME emerge
  VERSION 1.13
  PKG_TYPE regular
  CATEGORY standard
  REQUIRES ""
  MAINTAINER "XEmacs Development Team <xemacs-beta@xemacs.org>"

  ELCS
    emerge.elc

  DATA_FILES emerge.txt
  DATA_DEST "."
)
