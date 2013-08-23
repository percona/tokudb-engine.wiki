# Analyze Table

## Purpose
When analyze table is executed on a TokuDB table, TokuDB computes the cardinality of the data stored in the
table and makes it available to the MySQL query optimizer. See the cardinality wiki for details on the algorithm used to compute cardinality.

## Concurrency
MySQL 5.5 schedules analyze table with a shared read meta data lock.  The MDL_SHARED_READ meta data locking level is used.  This lock allows concurrent reads to the table, but prohibits concurrent writes to the table, while the table is being analyzed.