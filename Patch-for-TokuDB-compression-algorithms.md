TokuDB supports 4 compression algorithms: no compression, quicklz, zlib, and lzma. 

For MySQL, we added these compression types to the row format, so that commands like 'create table', and 'alter table' can use them.  MariaDB uses the compression table option to select the compression level.