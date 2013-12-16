## Goals
* Run TokuDB in MariaDB 5.5

## Status
* MariaDB 5.5.30 TokuDB 7.1.0 GA

## Rebase onto MariaDB 5.5.34
* import source
* remove bison generated files
* remove storage/tokudb
* remove extra/jemalloc
* refactor extended keys (remove other_db_type garbage)
* merge commits from mariadb-5.5.30
