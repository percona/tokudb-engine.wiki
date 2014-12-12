## Replication with TokuDB
TokuDB uses the replication protocols provided by MySQL and MariaDB, so MySQL replication just works with TokuDB.  However, TokuDB changed the replication implementation to speed up common replication performance problems.

## Problem 1: Write throughput does not scale on the master
Suppose that the throughput of write intensive applications on the master does not scale with the number of clients.  MySQL uses a two phase commit (2PC) algorithm to synchronize the state of its binary log with the state of the tables that were written.  Fsync's are used to ensure that the data is persistent.  Prior to MySQL 5.6, the fsync of the binary log did NOT use a group commit algorithm to amortize the cost of the fsync over many transactions.  Since fsync's are SLOW, the throughput of the master running MySQL 5.5 is limited by the fsync throughput on the binary log.  

MySQL 5.6 (and MariaDB) use a group commit algorithm for the binary log.  The storage engines involved in 2PC transactions need to support this algorithm, and the changes to TokuDB to support the binary log group commit algorithm are described in [TokuDB's binary log group commit wiki](https://github.com/Tokutek/tokudb-engine/wiki/Binary-Log-Group-Commit-with-TokuDB).

## Problem 2: The slave hits an I/O bottleneck and lags behind the master
Suppose that the slave lags behind the master because the slave hits an I/O bottleneck on its storage system.  The slave replication code does point queries for write, delete, and update replication events even when the entire row image is in the binary log replication event.  This is fine for update in place data structures like a B-tree.  However, fractal tree messaging on TokuDB tables can be used to handle write, delete and update replication events to avoid the hidden point queries for these events.  We call this feature 
[Read Free Replication](https://github.com/Tokutek/tokudb-engine/wiki/Read-Free-Replication-with-TokuDB).

## Problem 3: The single threaded slave hits an I/O bottleneck
Suppose that the slave still lags behind the master even when read free replication is enabled. We are investigating methods to address slave I/O bottlenecks in the
[Replication Slave Performance with TokuDB](https://github.com/Tokutek/tokudb-engine/wiki/Replication-Slave-Performance-with-TokuDB) wiki.

## Problem 4: The single threaded slave hits a CPU bottleneck
Suppose that a single slave thread hits a CPU bottleneck when executing replication events.  The parallel replication features in [MySQL 5.7](http://mysqlhighavailability.com/multi-source-replication-and-multi-threaded-applier-enhancements-preview/) and [MariaDB 10](https://mariadb.com/kb/en/mariadb/documentation/replication/standard-replication/parallel-replication/) can solve this problem by speading the replication load across multiple threads.  Hopefully, group commit algorithms can be used effectively.






