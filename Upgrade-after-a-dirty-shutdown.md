TokuDB runs recovery when TokuDB starts up and its recovery log does not end with a clean shutdown log entry.  The version of the recovery log must be the same as the version of the recovery software.  When these versions are different, TokuDB recovery does not run and TokuDB initialization fails. 

Unfortunately, many MySQL users expect that new MySQL versions can run recovery on older versions of the database files.  If there is a version mismatch, the MySQL user must install the correct older version, run recovery with it, do a clean shutdown, and then install and the new version of the software.  This is a pain.  We describe how TokuDB can support several versions of its recovery log and other files so that upgrade is much simpler.

