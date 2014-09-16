## Replication Slave Performance on TokuDB
Problems
* Slave lag.
* Slow read query performance on the slave.

Causes
* The slave hits an I/O bottleneck.
* The single threaded slave does not have enough CPU to handle the replication stream.

Solutions
* No fractal tree reads for write, delete, and update replication events.
* Fractional fsync cost for each replication event.
* Parallel replication.

## Read free replication
When row based replication is used, an image of the row is written into the binary log for write, delete, and update operations.  The slave can use the row image from the binary log to avoid reading the row from the table.  This read free replication design can reduce the I/O load on the slave significantly.

When handling write rows, delete rows, and update rows log events, a MySQL replication slave uses extra queries to verify various properties of the slave's version of the table.  For the write rows event, the table's storage engine does hidden queries to verify the uniqueness properties of the indexes on the table.  For the delete rows and update rows events, the MySQL replication slave looks up the row prior to deleting it or updating it, respectively.  

Write rows log event
* When the master successfully inserts a row into a table, it puts a write rows event into the log.
* There must have been no uniqueness violations on the master, unless the client application takes responsibility by setting 'unique_checks=OFF'.
* The slave will stop replication if there is a uniqueness violation when it tries to write the row.
* The cost of a uniqueness check is a point query into the tree, which can result in a costly I/O read.
* If the slave is read only, then the uniqueness checks can be avoided since only replication events can change a table and the master already ran uniqueness checks.
* TokuDB avoids the unique checks on the primary key and any unique secondary keys for write rows log events.  TokuDB handles the write row event by constructing a fractal tree insert message from the binlog write event row images and putting a fractal tree insert message into the fractal tree.  This has amortized write cost.  The combination of no unique checks on the slave and TokuDB fractal tree messaging results in no reads for write replication events.

Delete rows log event
* When the master successfully deletes a row from the table with row based replication, it puts a delete rows event into the log.
* The replication slave uses the row image from the delete rows event to read the row from the table even though the row image is already in the binlog.  If the row does not exist, then slave replication stops.
* TODO

Update rows log event
* The replication slave uses the row image from the update rows log event to read the row from the table even though the row image is already in the binlog. If the row does not exist, then slave replication stops.
* TODO

## Fractional fsync cost per replication event
Where are the fsync's?
* 2PC transactions
* relay log
* relay.info
* master.info

Reduced fsync's
* TODO

Parallel replication
* Per database parallelism in MySQL 5.6.
* GTID based parallelism in MariaDB 10.0.

## MySQL configuration
Master variables
* server-id=
* log-bin=
* sync_binlog=ON
* binlog_format=ROW (default STATEMENT).  Put the row image into the binary log.
* binlog_row_image=FULL (default FULL, MySQL 5.6).  Put the full row image into the binary log.

Slave variables
* server-id=
* log-bin=
* read_only=ON (default OFF). Run the slave in read only mode.
* master_info_repository=TABLE (MySQL 5.6)
* sync_master_info=1
* relay_log_info_repository=TABLE (MySQL 5.6)
* sync_relay_log_info=1
* slave_parallel_workers (MySQL 5.6)
* slave_parallel_threads (MariaDB 10)

TokuDB slave variables
* tokudb_rpl_unique_checks=OFF (default ON).  Turn off tokudb unique checks for a write row log event or an update row log event.
* tokudb_rpl_unique_checks_delay=MILLISECONDS (default 0).  Simulate a long disk read by sleeping for some time prior to the unique checks query.
* tokudb_rpl_lookup_rows=OFF (default ON).  Turn off row lookups for a delete row log event or an update row log event.
* tokudb_rpl_lookup_rows_delay=MILLISECONDS (default 0).  Simulate a long disk read by sleeping for some time prior to the row lookup query.

## Tests

### Basic MySQL tests
Tables
* table t(a) no pk;
* table t(a, pk(a));
* table t(a, b, pk(b));
* table t(a, b, pk(a), unique(b));

Global config
* Read only slave ON/OFF
* Client on master unique_checks ON/OFF
* binlog_row_images FULL/!FULL

Write rows
* tokudb_rpl_unique_checks ON/OFF
* Primary key
* Unique secondary key

Delete rows
* tokudb_rpl_lookup_rows ON/OFF

Update rows
* tokudb_rpl_unique_checks ON/OFF
* Primary key
* Unique secondary key
* tokudb_rpl_lookup_rows ON/OFF

### Performance tests

### Correctness tests

