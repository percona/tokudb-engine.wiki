## Replication with TokuDB
MySQL replication works with TokuDB since TokuDB did not change the replication protocols.  However, TokuDB changed the replication implementation to address common replication performance problems.

## Problem 1: Write throughput does not scale on the master
The throughput of write intensive applications on the MySQL master does not scale with the number of clients.  MySQL uses a two phase commit (2PC) algorithm to synchronize the state of its binary log with the state of the tables that were written.  Fsync's of the various files are used to ensure that the data in the files is persistent.  Prior to MySQL 5.6, the fsync of the MySQL binary log did not use a group commit algorithm to amortize the cost of the fsync over many transactions.  Since fsync's are SLOW, the throughput of the master is limited by the fsync throughput of the binary log.  

MySQL 5.6 (and MariaDB) added a group commit algorithm for the binary log.  The storage engines involved in 2PC transactions need to support this algorithm, and the changes to TokuDB to support the binary log group commit algorithm are described in [TokuDB's binary log group commit wiki](https://github.com/Tokutek/tokudb-engine/wiki/Binary-Log-Group-Commit-with-TokuDB).

## Problem 2: The slave hits an I/O bottleneck and lags behind the master
The MySQL slave lags behind the master because the slave hits an I/O bottleneck.  In addition, this I/O bottleneck limits the throughput of read queries on the slave. We found that the slave replication code does point queries for write, delete, and update replication events even when the entire row images is stored in the binary log replication event.  This is fine for update in place data structures like a B-tree.  However, we can use fractal tree messaging and avoid the hidden point queries for these events.  We call this feature 
[Read Free Replication](https://github.com/Tokutek/tokudb-engine/wiki/Read-Free-Replication-with-TokuDB).

## Problem 3: The single threaded slave hits I/O and CPU bottlenecks

[Replication and Fsync's](https://github.com/Tokutek/tokudb-engine/wiki/Replication-and-Fsync's)




