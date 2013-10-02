# A Table Open Stall Caused by Conflicting Transactions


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

When we create new table and populate it from some other existing table, the table creation stalls until the TokuDB lock timeout expires. 
```
mysql> create table t select * from s;
Query OK, 0 rows affected (1 min 0.05 sec)
Records: 0  Duplicates: 0  Warnings: 0
```
The long table creation for 'create table select from' statements is the first bug.

Meanwhile, some other MySQL client table open operations gets stalled.
```
other mysql> create table x (id int primary key);
Query OK, 0 rows affected (0.02 sec)

other mysql> select * from x;
Empty set (51.98 sec)
```
