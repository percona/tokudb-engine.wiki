# Lock Visualization in TokuDB

TokuDB TODO...

TokuDB stores these locks in an in memory data structure called the lock tree.

The lock tree stores the set of range locks granted to each transaction.

In addition, the lock tree stores the set of locks that are not granted due to a conflict with locks granted to some other transaction.
When these other transactions are retired, these pending lock requests are retried.
If a pending lock request is not granted before the lock timer expires, then the lock request is aborted.

Lock visualization in TokuDB exposes the state of the lock tree with tables in the information schema.

We also provide a mechanism that may be used by a database client to retrieve details about lock conflicts that it encountered while executing a transaction.

## The 'tokudb_trx' table

The 'tokudb_trx' table in the information schema maps TokuDB transaction identifiers to MySQL client identifiers.
This mapping allows one to associate a TokuDB transaction with a MySQL client operation.
TODO

## The 'tokudb_locks' table

The 'tokudb_locks' information schema table contains the set of locks granted to TokuDB transactions.
TODO

## The 'tokudb_lock_waits' table

The 'tokudb_lock_waits' information schema table contains the set of lock requests that are not granted due to a lock conflict with some other transaction.
TODO

## The 'tokudb_lock_timeout_debug' session variable

The 'tokudb_lock_timeout_debug' session variable controls how lock timeouts and lock deadlocks seen by the database client are reported.

When 0, no lock timeouts or lock deadlocks are reported.

When bit 0 is set, a JSON document that describes the lock conflict is stored in the 'tokudb_last_lock_timeout' session variable.

When bit 1 is set, a JSON document that describes the lock conflict is printed to stderr.

## The 'tokudb_last_lock_timeout' session variable

The 'tokudb_last_lock_timeout' session variable contains a JSON document that describes the last lock conflict seen by the current MySQL client.
It gets set when a blocked lock request times out or a lock deadlock is detected.
The 'tokudb_lock_timeout_debug' session variable should have bit 0 set.

## How to get lock wait information for the last lock timeout

```
mysql> insert into t values (42);
lock wait timeout
mysql> show variables like 'tokudb_last_lock_timeout';
```

## How to find all of the locks for a specific TokuDB transaction

```
select * from tokudb_locks,processlist 
where locks_trx_id = 42 and locks_mysql_thread_id = id;
```

## How to find clients that are blocked on a TokuDB lock

```
select * from tokudb_lock_waits,tokudb_trx,processlist 
where requesting_trx_id = trx_id and trx_mysql_thread_id = id;
```

## How to find the clients that are blocking another client

```
select * from tokudb_lock_waits,tokudb_trx,processlist 
where blocking_trx_id = trx_id and trx_mysql_thread_id = id;
```