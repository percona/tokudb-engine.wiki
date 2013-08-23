# Analyze Table for TokuDB Tables

## Purpose
When analyze table is executed on a TokuDB table, TokuDB computes the cardinality of the data stored in the
table and makes it available to the MySQL query optimizer. See the cardinality wiki for details on the algorithm used to compute cardinality.

## Concurrency
MySQL 5.5 runs analyze table with MDL_SHARED_READ meta data lock. This allows other commands to read data from the table while analyze table is running. This prohibits other commands to write data to the table while the analyze table is running.
