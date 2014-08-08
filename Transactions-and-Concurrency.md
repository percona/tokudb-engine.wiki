## Transactions and Concurrency
TokuDB uses [two-phase locking](http://en.wikipedia.org/wiki/Two-phase_locking) in its 
transactional concurrency control algorihm. A transaction acquires locks while it
executes.  This is the lock expansion phase.  A transaction releases its locks when 
it commits or aborts.  This is the retiring phase.  Within a single transaction, 
the phases never overlap.  This algorithm and its variants have been proven to
provide [serializability](http://en.wikipedia.org/wiki/Serializability), which is a nice property to have.

## Lock types
TokuDB use two types of locks.
* Read locks are exclusive locks (yes, exclusive locks). This may limit concurrency in some cases. 
* Write locks are exclusive locks.

## Lock tree
TokuDB stores locks in an in memory data structure called the lock tree.  The lock tree
contains the set of locks currently owned by each live transaction.  In addition, the
lock tree contains the set of transactions that are waiting for a lock owned by another
transaction.

## Lock ranges
The lock tree stores lock ranges which have a left and right edge.  All of the space
between these edges is locked.

A point lock is a range lock where the left and right edges are the same.

## Lock tree escalation
Since the lock tree is an in memory data structure with a limit on its size, what happens
when the limit is reached?  When this happens, lock escalation runs.  The goal of lock
escalation is to shrink the memory footprint of the locks.  It does this by merging
adjacent range locks that are owned by the same transaction into a single larger range
lock. The merge will include the gap space between the original range locks in the merged
lock.

The lock tree runs lock escalation when the size of the locks in the lock tree exceeds one
of two limits.  The first limit applies to a big transaction and is 1/2 of the lock memory.
When this limit is hit and a big transaction is trying to acquire a lock, lock escalation is
run on this client thread.  Other client threads that also own a big transaction wait for
this lock escalation to complete.  Other client threads that own a small transaction continue
to run.  This algorithm assigns the cost of lock escalation to the clients that own a lot 
of locks, and allows the small transactions to not be stalled by the escalation activity 
caused by big transactions.

A big transaction is a transaction with a rollback log that got too big and spilled to the
'tokudb.rollback' file.  A small transaction still fits in memory.

## Transaction isolation levels
MySQL supports several [transaction isolation levels](http://dev.mysql.com/doc/refman/5.5/en/set-transaction.html).  Each of these transaction isolation levels use different locking strategies.

TokuDB implements locking strategies similar to [InnoDB's locking strategies](http://dev.mysql.com/doc/refman/5.5/en/innodb-locks-set.html).

## Examples

### Insert
* All isolation levels
  * Write lock points written

### Insert select
* Serializable
* Repeatable read
  * Read lock ranges read
  * Write lock points written
* Read committed
  * Write lock points written
* Read uncommitted

### Create select
* Serializable
* Repeatable read
  * Read lock ranges read
  * Write lock target table
* Read committed
  * Write lock target table
* Read uncommitted

### Select
* Serializable
  * Read lock ranges read
* Repeatable read
  * Snapshot read, no locks
* Read committed
  * Snapshot read, no locks
* Read uncommitted

### Update
* All isolation levels
  * Read lock ranges read
  * Write lock points written 

### Delete
* All isolation levels
  * Read lock ranges read
  * Write lock points written
