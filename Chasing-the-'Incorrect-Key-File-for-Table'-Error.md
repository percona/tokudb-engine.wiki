# Chasing the 'Incorrect Key File for Table' Error

## Race in secondary index query

```
mysql> show create table t;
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

Set a variable that forces a delay between reading a row from the index on 'k' and then using the retrieved
primary key to read the full row from the hidden primary index.
```
mysql 2> set tokudb_read_full_row_delay=10000000;
```

```
mysql 2> select * from t force index (x) where x>0;
blocked sleeping
```

```
mysql 1> delete from t where x=1;
Query OK, 1 row affected (0.00 sec)
```

```
mysql 2> resumes after the sleep completes
ERROR 1034 (HY000): Incorrect key file for table 't'; try to repair it
```

## /tmp file system out of space

When running the random query generator, one of the queries failed.

```
013-09-27T05:16:39 Query: SELECT * FROM (mysql . general_log AS table1 INNER JOIN INFORMATION_SCHEMA . INNODB_BUFFER_PAGE AS table2 ON ( table2 . SPACE = table1 . user_host ) ) ORDER BY table1 . thread_id LIMIT 168 failed: 126 Incorrect key file for table '/data/mysql7/performance_schema_vardir/tmp/#sql_6b8_17.MYI'; try to repair it
```

Since this query requires a sort, MySQL creates a hidden temporary table called '#sql_6b8_17.MYI' to hold the intermediate results.  Some error occurred when the execution of the query did some operation on this MyISAM temporary table.  What could it be?

The client sees the ER_NOT_KEYFILE error.  MySQL maps the storage engine HA_ERROR_CRASHED to ER_NOT_KEYFILE.
So, we need to track down where MyISAM returns the HA_ERROR_CRASHED error.  Unfortunately, the MyISAM storage engine has lots of places where it returns HA_ERROR_CRASHED.  We decided to focus on the my_write function.

We found that the MyISAM mi_write function eventually got an ENOSPC (no space) error when trying to write data to one of its files.  The file system ran out of space.  In this case, MyISAM throws the HA_ERROR_CRASHED error up the chain and the MySQL client gets the 'incorrect key file for table' error.  

## Others