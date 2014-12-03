## Replication with TokuDB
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




