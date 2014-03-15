## Goals
* Run TokuDB 7.1.5+ on MariaDB 10.0

## Features
* Use MariaDB's clustering key attribute (done)
* Use MariaDB's compression attribute (todo)

## Changes
* Use ft-index head of master
* Use ft-engine head of ma1009
* Update CMakeLists.txt (ft-index reorg)
* get_key_parts changed (done)
* MRR API changed (done)
* readfrm API changed (done)
* discover API changed (disabled)
* Dynamic_array elements API changed (done)
* HA_OPTION_CREATE_FROM_ENGINE missing (done)

## Status
* TokuDB compiles