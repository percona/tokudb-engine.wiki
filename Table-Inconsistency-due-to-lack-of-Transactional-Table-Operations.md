## Introduction
MySQL 5.6 (and previous versions) does not support transactional data definition at either the SQL interface or the storage engine interface.  The lack of transactions data definition can result in inconsistencies in the meta-data that define a table if the MySQL server crashes while data definition operations are running.  We show some examples with TokuDB and InnoDB.

## Table Creation

## Table Deletion

## Partitioned Table Creation

## Partitioned Table Deletion

