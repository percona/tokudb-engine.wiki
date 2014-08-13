## Tokutek

## Percona Server

## MariaDB 10
```
MariaDB [test]> create table t_default (x int, y int);

MariaDB [test]> show create table t_default;
CREATE TABLE `t_default` (
  `x` int(11) DEFAULT NULL,
  `y` int(11) DEFAULT NULL
) ENGINE=TokuDB DEFAULT CHARSET=latin1 `compression`='tokudb_zlib'
```

```
MariaDB [test]> show variables like 'tokudb_row_format';
tokudb_zlib
```

```
MariaDB [test]> create table t_uncompressed (x int, y int) compression=tokudb_uncompressed;

MariaDB [test]> show create table t_uncompressed;
CREATE TABLE `t_uncompressed` (
  `x` int(11) DEFAULT NULL,
  `y` int(11) DEFAULT NULL
) ENGINE=TokuDB DEFAULT CHARSET=latin1 `compression`=tokudb_uncompressed
```

```
MariaDB [test]> create table t_quicklz (x int, y int) compression=tokudb_quicklz;

MariaDB [test]> show create table t_quicklz;
CREATE TABLE `t_quicklz` (
  `x` int(11) DEFAULT NULL,
  `y` int(11) DEFAULT NULL
) ENGINE=TokuDB DEFAULT CHARSET=latin1 `compression`=tokudb_quicklz
```

```
MariaDB [test]> create table t_zlib (x int, y int) compression=tokudb_zlib;

MariaDB [test]> show create table t_zlib;
CREATE TABLE `t_zlib` (
  `x` int(11) DEFAULT NULL,
  `y` int(11) DEFAULT NULL
) ENGINE=TokuDB DEFAULT CHARSET=latin1 `compression`=tokudb_zlib
```

```
MariaDB [test]> create table t_lzma (x int, y int) compression=tokudb_lzma;

MariaDB [test]> show create table t_lzma;
CREATE TABLE `t_lzma` (
  `x` int(11) DEFAULT NULL,
  `y` int(11) DEFAULT NULL
) ENGINE=TokuDB DEFAULT CHARSET=latin1 `compression`=tokudb_lzma
```
