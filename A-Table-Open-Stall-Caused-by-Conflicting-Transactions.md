# A Table Open Stall Caused by Conflicting Transactions
We found that 'create table select from' statements stall for a period of time equal to the TokuDB lock timeout.
In addition, the stall occurs while holding a mutex used to serialize parts of the TokuDB storage engines open and close handler functions.
This causes any other open or close operation on unrelated tables to stall on the mutex.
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
The long table creation for 'create table select from' statements is the first bug.

Meanwhile, other MySQL client table open operations gets stalled.
```
other mysql> create table x (id int primary key);
Query OK, 0 rows affected (0.02 sec)

other mysql> select * from x;
Empty set (51.98 sec)
```

## The Bug

## The Bug Fix
