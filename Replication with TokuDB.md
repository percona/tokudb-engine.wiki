## Replication with TokuDB
MySQL replication works with TokuDB since TokuDB did not change the replication protocols.  However, TokuDB changed the replication implementation to address common replication performance problems.

Problem 1: The throughput of write intensive applications on the MySQL master does not scale with the number of clients.  MySQL uses a two phase commit protocol to synchronize the state of its binary log with the state of the tables that were written.  Fsync's of the various files are used to ensure that the data in the files is persistent.  Prior to MySQL 5.6, the fsync of the MySQL binary log did not use a group commit algorithm to amortize the cost of the fsync over many transactions.  Since fsync's are SLOW, the throughput of the master would be limited by the fsync throughput of the binary log.  

MySQL 5.6 (and MariaDB) added a group commit algorithm for the binary log.  The storage engines involved in 2PC transactions need to support this algorithm, and the changes to TokuDB to support the binary log group commit algorithm are described in [TokuDB's binary log group commit wiki](https://github.com/Tokutek/tokudb-engine/wiki/Binary-Log-Group-Commit-with-TokuDB).

Problem 2: The MySQL slave lags behind the master because the slave hits an I/O bottleneck.  In addition, this I/O bottleneck limits the read query throughput of the slave.

Problem 3: The single threaded MySQL slave 


Problems
* Can not scale write performance on the master.
* Slave lag.
* Slow read query performance on the slave.

Causes
* The fsync's of the binary log on the master are serialized.
* The slave hits an I/O bottleneck.
* The single threaded slave does not have enough CPU to handle the replication stream.

Solutions
* Use binary log group commit algorithm with TokuDB.
* No fractal tree reads for write, delete, and update replication events.
* Fractional fsync cost for each replication event.
* Parallel replication.

Links
* [Binary Log Group Commit](https://github.com/Tokutek/tokudb-engine/wiki/Binary-Log-Group-Commit-with-TokuDB)
* [Read Free Replication](https://github.com/Tokutek/tokudb-engine/wiki/Read-Free-Replication-with-TokuDB)
* [Replication and Fsync's](https://github.com/Tokutek/tokudb-engine/wiki/Replication-and-Fsync's)




