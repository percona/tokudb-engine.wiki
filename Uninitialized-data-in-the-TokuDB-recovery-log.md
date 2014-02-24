A TokuDB test run with valgrind reported an uninitialized data error when writing a recovery entry into the TokuDB recovery log.
```
==1032== Syscall param write(buf) points to uninitialised byte(s)
==1032==    at 0x3EFA60E4ED: ??? (in /lib64/libpthread-2.12.so)
==1032==    by 0xB894038: toku_os_full_write(int, void const*, unsigned long) (file.cc:249)
==1032==    by 0xB83248A: write_outbuf_to_logfile(tokulogger*, __toku_lsn*) (logger.cc:513)
==1032==    by 0xB83326C: toku_logger_maybe_fsync(tokulogger*, __toku_lsn, int, bool) (logger.cc:836)
==1032==    by 0xB8327DE: toku_logger_fsync_if_lsn_not_fsynced(tokulogger*, __toku_lsn) (logger.cc:586)
==1032==    by 0xB8493E6: toku_txn_maybe_fsync_log(tokulogger*, __toku_lsn, bool) (txn.cc:600)
==1032==    by 0xB7B4EBB: toku_txn_commit(__toku_db_txn*, unsigned int, void (*)(__toku_txn_progress*, void*), void*, bool, bool) (ydb_txn.cc:198)
==1032==    by 0xB7B55E9: locked_txn_commit_with_progress(__toku_db_txn*, unsigned int, void (*)(__toku_txn_progress*, void*), void*) (ydb_txn.cc:338)
==1032==    by 0xB798B04: commit_txn_with_progress(__toku_db_txn*, unsigned int, THD*) (hatoku_hton.cc:638)
==1032==    by 0xB798E82: tokudb_commit(handlerton*, THD*, bool) (hatoku_hton.cc:679)
==1032==    by 0x655597: ha_commit_low(THD*, bool, bool) (handler.cc:1496)
==1032==    by 0x726681: TC_LOG_MMAP::commit(THD*, bool) (log.cc:2642)
==1032==    by 0x6553F0: ha_commit_trans(THD*, bool, bool) (handler.cc:1439)
==1032==    by 0x8A825F: trans_commit_stmt(THD*) (transaction.cc:434)
==1032==    by 0x7E95E2: mysql_execute_command(THD*) (sql_parse.cc:4997)
```
TokuDB should not be storing uninitialized data into a fractal tree, so we need to find the the code that neglected to store valid data.  An update SQL statement, which uses a read modify write algorithm, was being committed. 


