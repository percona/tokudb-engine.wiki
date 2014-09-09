## Replication Slave Performance
Slave lag.

Caused by the slave hitting CPU	and I/O	bottlenecks.

## Objectives
No disk read cost.

Amortized disk write cost.

Reduced number of fsyncs.

Amortized fsync cost.

## Replication events
Write rows log event.

Delete rows log event.

Update rows log event.

## Fsyncs
Durability

2PC transactions

master.info

relay.info

## Parallel replication
Per database parallelism in MySQL 5.6.

GTID based parallelism in MariaDB 10.0.

## MySQL master configuration
server-id=N

log-bin=mysql-bin

sync_binlog=ON

binlog_format=ROW (default STATEMENT).
Put the row image into the binary log.

binlog_row_image=FULL (default FULL).
Put the full row image into the binary log.

## MySQL slave configuration
server-id=N

read_only=ON (default OFF).
Run the slave in read only mode.

master_info_repository=TABLE

sync_master_info

relay_log_info_repository=TABLE

sync_relay_log_info

tokudb_rpl_unique_checks=OFF (default ON).
Turn off tokudb unique checks for a write row log event or an update row log event.

tokudb_rpl_unique_checks_delay=MILLISECONDS (default 0).  Simulate a long disk read by sleeping for some time prior to the unique checks query.

tokudb_rpl_lookup_row=OFF (default ON).
Turn off row lookups for a delete row log event or an update row log event.

tokudb_rpl_lookup_row_delay=MILLISECONDS (default 0).   Simulate a long disk read by sleeping for some time prior to the row lookup query.