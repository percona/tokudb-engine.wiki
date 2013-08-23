# Optimize Table

## Purpose
Fractal trees store messages in non-leaf buffers.  Optimize table pushes a broadcast optimize messages into the root of the fractal tree.  When this message is executed on a leaf entry, it cause the leaf entry state to be garbage collected.   Optimize table also flushes messages that are buffered in the non-leaf nodes of the fractal tree to the leaf nodes.  

When optimize table completes, the fractal tree will have most if not all of the buffered messages pushed down to the leaf nodes where they are applied to the leaf entries.

## Concurrency
MySQL 5.5 schedules optimize table with a shared no read no write meta data lock. The MDL_SHARED_NO_READ_WRITE meta data locking level is used.  This lock prohibits concurrent reads and concurrent writes to the table while the table is being optimized.

TokuDB allows concurrent reads and writes to the table while the table is being optimized.  TokuDB downgrades the meta data lock from MDL_SHARED_NO_READ_WRITE to MDL_SHARED_WRITE, which allows concurrent reads and writes.

## Processlist Info
While optimize table is running, it periodically updates the process info with its progress.

## Cache flushing
MySQL 5.5 closes the table when optimize table completes, and this causes the TokuDB cache to be flushed.