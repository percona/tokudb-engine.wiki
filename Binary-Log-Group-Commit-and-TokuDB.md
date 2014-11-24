MySQL uses 2 phase commit protocol to synchronize the MySQL binary log with the recovery logs of the storage engines.  Since fsync's are used to ensure the durability of the data in the various logs, and fsync's can be very slow compared to memory, the fsync can easily become a system bottleneck.  A group commit algorithm can be used to amortize the fsync cost over many log writes.  The binary log group commit algorithm is an algorithm intended to amortize the cost of the fsync of the binary log over many transactions.

The implementation of binary log group commit is different on MySQL and MariaDB.  

[Binary Log Group Commit in MySQL 5.6](http://mysqlmusings.blogspot.com/2012/06/binary-log-group-commit-in-mysql-56.html)

