# Chasing the 'Incorrect Key File for Table' Error

## /tmp file system out of space

## Race in secondary index query

```
mysql> show create table t;
+-------+----------------------------------------------------------------------------------------------------------------------------------------------------------+
| Table | Create Table                                                                                                                                             |
+-------+----------------------------------------------------------------------------------------------------------------------------------------------------------+
| t     | CREATE TABLE `t` (
  `x` int(11) DEFAULT NULL,
  `y` int(11) DEFAULT NULL,
  KEY `x` (`x`)
) ENGINE=TokuDB DEFAULT CHARSET=latin1 ROW_FORMAT=TOKUDB_ZLIB |
```

```
mysql 1> insert into t values (1,6);
Query OK, 1 row affected (0.00 sec)
```

```
mysql 2> set session transaction isolation level read uncommitted;
Query OK, 0 rows affected (0.00 sec)
```

```
mysql 2> set tokudb_read_full_row_delay=10000000;
```

```
mysql 2> select * from t force index (x) where x>0;
blocked
```

```
mysql 1> delete from t where x=1;
Query OK, 1 row affected (0.00 sec)
```

```
mysql 2> resumes
ERROR 1034 (HY000): Incorrect key file for table 't'; try to repair it
```

## Others