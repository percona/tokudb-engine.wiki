## Introduction
Covering indexes can result in orders of magnitude performance improvements.
http://www.tokutek.com/2009/05/covering_indexes_orders_of_magnitude_improvements/

However, the definition of complex covering keys can get cumbersome.  

Tokutek introduced multiple clustering indexes into MySQL.
http://www.tokutek.com/2009/05/introducing_multiple_clustering_indexes
http://www.tokutek.com/2009/05/clustering_indexes_vs_covering_indexes

TokuDB now runs in MySQL 5.5, MariaDB 5.5, Percona Server 5.6, and MariaDB 10. 
Multiple clustering indexes are supported on all of these platforms.
However, the user interface to multiple clustering indexes is slightly different.
We describe the differences here.

## Tokutek's user interface for clustering keys
Tokutek added the clustering attribute to the key definition and extended the MySQL and MariaDB
grammar to use it.  We also tweaked the query optimizer to understand that clustering keys cover
all of the columns defined in the table.

One can create a TokuDB table with a secondary clustering key.
```
mysql> create table t (x int, y int, z int, key(x), clustering key(y));

mysql> show create table t;
| t     | CREATE TABLE `t` (
  `x` int(11) DEFAULT NULL,
  `y` int(11) DEFAULT NULL,
  `z` int(11) DEFAULT NULL,
  KEY `x` (`x`),
  CLUSTERING KEY `y` (`y`)
) ENGINE=TokuDB DEFAULT CHARSET=latin1 |
```

One can add a clustering key to an existing TokuDB table.
```
mysql> create clustering index z on t(z);

mysql> show create table t;
| t     | CREATE TABLE `t` (
  `x` int(11) DEFAULT NULL,
  `y` int(11) DEFAULT NULL,
  `z` int(11) DEFAULT NULL,
  KEY `x` (`x`),
  CLUSTERING KEY `y` (`y`),
  CLUSTERING KEY `z` (`z`)
) ENGINE=TokuDB DEFAULT CHARSET=latin1 |
```

## Percona Server's user interface to clustering keys
The clustering key user interface in Percona Server has the same grammar as
Tokutek's.  However, Percona decided to not allow clustering keys to be
created on InnoDB, which does not support them yet.  In contrast, Tokutek's implementation
silently ignores the clustering keywords for InnoDB. 

Percona Server will not create an InnoDB table with a secondary clustering key.
```
mysql> create table t (x int, y int, z int, clustering key(x)) engine=innodb;
ERROR 1478 (HY000): Table storage engine 'InnoDB' does not support the create option 'CLUSTERING'
```

Percona Server will not add a secondary clustering key.
```
mysql> create table t (x int, y int, z int, key(x)) engine=innodb;
Query OK, 0 rows affected (0.13 sec)

mysql> create clustering index z on t(z);
ERROR 1478 (HY000): Table storage engine 'InnoDB' does not support the create option 'CLUSTERING'
```

## MariaDB's user interface to clustering keys
When MariaDB ported TokuDB, they decided to not extended the grammar to support the clustering attribute, but
rather to have TokUDB define a clustering table option.
https://mariadb.com/kb/en/mariadb/mariadb-documentation/mariadb-storage-engines/storage-engines-storage-engine-development/engine-defined-new-tablefieldindex-attributes/
As a consequence, the user interface for clustering keys in MariaDB's port of TokuDB is different than
Tokutek's. 

## Portability