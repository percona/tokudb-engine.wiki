## Goals
* Run TokuDB on MariaDB 10

## Questions
* Use Mariadb's clustering key attribute?
* Use Mariadb's compression attribute?

## Changes
* Remove old version of TokuDB
* Ref ZLIB_LIBRARY in ft-index cmake files
* Remove jemalloc from ft-index/cmake_modules/TokuThirdParty.cmake
* MRR API changed
* readfrm API changed
* discover API changed
* Dynamic_array elements API changed

## Status
* TokuDB compile is broken