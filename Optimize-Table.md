# Optimize Table

## Purpose

## Concurrency
MySQL 5.5 schedules optimize table with a shared no read no write meta data lock. The MDL_SHARED_NO_READ_WRITE meta data locking level is used.  This lock prohibits concurrent reads and concurrent writes to the table while the table is being optimized.

TokuDB allows concurrent reads and writes to the table while the table is being optimized.  TokuDB downgrades the meta data lock from MDL_SHARED_NO_READ_WRITE to MDL_SHARED_WRITE, which allows concurrent reads and writes.

## Processlist Info

## Cache flushing
MySQL 5.5 closes the table when optimize table completes, and this causes the TokuDB cache to be flushed.