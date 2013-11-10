## Goals
* Integrate Tokutek's TokuDB software into MariaDB 10.

## Changes
* Remove MariaDB old version of TokuDB.
* Ref ZLIB_LIBRARY in cmake files.
* Remove jemalloc from ft-index/cmake_modules/TokuThirdParty.cmake
* MariaDB 10 MRR API changed
* readfrm API changed
* FRM discover API changed
* Dynamic_array API changed

## Status
* TokuDB compile is broken.