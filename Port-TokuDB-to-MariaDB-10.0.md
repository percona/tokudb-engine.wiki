## Goals
* Run TokuDB 7.1.6 on MariaDB 10.0

## Features
* Use MariaDB's clustering key attribute (done)
* Use MariaDB's compression attribute (done)

## Changes
* Use ft-index head of master
* Use ft-engine head of master
* Update CMakeLists.txt (ft-index reorg)
* get_key_parts changed (done)
* MRR API changed (done)
* readfrm API changed (done)
* discover API changed (done)
* Dynamic_array elements API changed (done)
* HA_OPTION_CREATE_FROM_ENGINE missing (done)

## 10.0.10 changes
* merge compression table option
* build without partition storage engine
* set covering keys
* discover table names
* auto increment

## Status
* TokuDB compiles
