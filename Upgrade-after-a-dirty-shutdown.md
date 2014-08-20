TokuDB runs recovery when TokuDB starts up and its recovery log does not end with a clean shutdown log entry.  The version of the recovery log must be the same as the version of the recovery software.  When these versions are different, TokuDB recovery does not run and TokuDB initialization fails. 

Unfortunately, many MySQL users expect that new MySQL versions can run recovery on older versions of the database files.  If there is a version mismatch, the MySQL user must install the correct older version, run recovery with it, do a clean shutdown, and then install the new version of the software.  This is a pain.  We describe how TokuDB can support several versions of its recovery log and other files so that upgrade is much simpler.

Lets limit the scope of versions to those >= fractal tree version 24, or >= TokuDB 7.0.0.  Older versions will require a clean shutdown prior to upgrade.

TokuDB 7.0.0 through 7.1.0 use fractal tree version 24.

TokuDB 7.1.5 through 7.1.8 use fractal tree version 25.

TokuDB 7.5.0 will use fractal tree version 27.

What is the difference between fractal tree version 24 and 25?
* hash codes removed from the rollinclude log entry, but rollinclude log entry type code unchanged. 
* no other log entry changes including the xstillopen log entry.
* no change to the serialized_rollback_log struct.

How to support version 24 logs?
* Need to be able to accept version 24 through LATEST log files.
* Need to be able to decode version 24 rollinclude log entries and LATEST rollinclude log entries.

What is the difference between fractal tree version 25 and 26?

What is the difference between fractal tree version 26 and 27?




