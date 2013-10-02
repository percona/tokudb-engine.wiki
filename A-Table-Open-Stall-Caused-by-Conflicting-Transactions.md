# A Table Open Stall Caused by Conflicting Transactions
One of our customers reported a stall problem that occurs when TokuDB is handling a 'create table select from' statement.
They reported that 'create table select from' statements stall for a period of time equal to the TokuDB lock timeout.
This indicates a lock conflict between multiple transactions.
In addition, they reported that other clients that were opening unrelated tables were also stalled.
This indicates that some shared mutex is held too long.
We discuss details about this bug and how it was fixed.

## Example

Suppose that we set the tokudb lock timeout to 60 seconds just to exaggerate the stall.
```
mysql> set global tokudb_lock_timeout=60000;
Query OK, 0 rows affected (0.00 sec)
```

We then create a simple table.
```
mysql> create table s (id int primary key);
Query OK, 0 rows affected (0.02 sec)
```

When we create new table (t) and populate it from some other table (s), the table creation stalls until the TokuDB lock timeout expires. 
```
mysql> create table t select * from s;
Query OK, 0 rows affected (1 min 0.05 sec)
Records: 0  Duplicates: 0  Warnings: 0
```
The long table creation time is the first bug.

Meanwhile, other MySQL client table open operations gets stalled.
```
other mysql> create table x (id int primary key);
Query OK, 0 rows affected (0.02 sec)

other mysql> select * from x;
Empty set (51.98 sec)
```

## The Bug
MySQL will create a TokuDB handler object for each MySQL client that opens a TokuDB table.
Since these handler objects share handles to the fractal trees, there must be some coordination when opening and closing these objects.
The TokuDB storage engine uses the 'tokudb_mutex' to serialize the table open and close functions.

TODO

The 'create table select from' statement uses a single TokuDB transaction to create the new table, open the new table, and populate the new table from the source table.  

In addition, the stall occurs while holding a mutex used to serialize parts of the TokuDB storage engines open and close handler functions.
This causes any other open or close operation on unrelated tables to stall on the mutex.

TODO

## The Bug Fix
The bug fix is quite simple.  
Just use the statement transaction rather than a new transaction to check whether or not the table is empty when the table is being opened.
This avoids the lock timeout since lock conflicts are impossible with a single transaction.
Since the lock timeout is avoided, the 'tokudb_mutex' is not held for long periods of time, which solves the serialization problem.
