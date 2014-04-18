## Checkpoint Lock
The ```tokudb_checkpoint_lock``` session variable allows an application to lock out TokuDB checkpoints.  This mechanism can be used to take consistent snapshots of the TokuDB fractal tree files and recovery log files while TokuDB is running.

### The TokuDB checkpoint safe lock
The TokuDB checkpoint safe lock is a fair reader writer lock used to control TokuDB checkpoints.  A write lock is held on this lock when a TokuDB checkpoint is being taken.  A read lock prohibits the TokuDB checkpoint.

### Grab the checkpoint safe lock
```
set tokudb_checkpoint_lock=1
```
This operation takes a read lock on the checkpoint safe reader writer lock.  It will block until a write lock on the checkpoint safe reader writer lock is released.  Since the TokuDB checkpoint mechanism takes a write lock, grabbing a read lock will lock out TokuDB checkpoints.

### Release the checkpoint safe lock
```
set tokudb_checkpoint_lock=0
```
This operations releases the read lock if it exists on the checkpoint safe reader writer lock.
