TokuDB uses nested transactions to support savepoints.  

When a savepoint is created, TokuDB creates a child transaction to capture its operations.  

If the savepoint is rolled back, then TokuDB aborts the transaction associated with the savepoint. 