## Checkpoint Lock and Snapshots

### Grab the checkpoint safe lock
```
set tokudb_checkpoint_lock=1
```

### Release the checkpoint safe lock
```
set tokudb_checkpoint_lock=0
```

### Data and logs in the same file system

### Data and logs in different file systems