## Changes
* Memory key parameter added to my_malloc, my_strdup, etc.  Needed to abstract these functions as tokudb_my_malloc, tokudb_my_strdup, etc.
* Set TokuDB's to DB_TYPE_UNKNOWN so that TokuDB's DB_TYPE_TOKUDB patch is not needed.
* Map TOKU_ZLIB to ROW_FORMAT_DEFAULT so that TokuDB's row format patch is not needed.

## Features
* Clustering keys are not supported.
* ZLIB compression is supported.  
* Quicklz, LZMA compression are not supported.
* Online alter table is supported.
* 32 columns per key is not supported.
* Auto increment any column is not supported.
* Default storage engine is InnoDB not TokuDB.
* TokuDB plugins must be manually installed.
* No mysql test patch, so TokuDB tests can not be run.
* No sql bench patch, so sql bench tests on TokuDB can not be run.
* No Tokutek backup.
