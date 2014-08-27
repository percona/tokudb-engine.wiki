Users of TokuDB expect to be able to take a snapshot of the TokuDB data and log files and use them with newer versions of the software.  The snapshot of the TokuDB's recovery log may occur when TokuDB is running, so the recovery log does not have a shutdown log entry at the end of the log.  Unfortunately, TokuDB will not run if its recovery log was not cleanly shut down and the version of the recovery log is older than the current version of TokuDB.  This interferes with upgrades.

See https://mariadb.atlassian.net/browse/MDEV-6173 for details.
