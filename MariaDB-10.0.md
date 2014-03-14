## Goals
* Run TokuDB on MariaDB 10.0

## Questions
* Use Mariadb's clustering key attribute?
* Use Mariadb's compression attribute?

## Changes
* Replace ft-index 
* Update CMakeLists.txt (ft-index reorg)
* get_key_parts changed (done)
* MRR API changed (disabled for now)
* readfrm API changed (done)
* discover API changed
* Dynamic_array elements API changed (done)
* HA_OPTION_CREATE_FROM_ENGINE missing

## Status
* TokuDB compile is broken