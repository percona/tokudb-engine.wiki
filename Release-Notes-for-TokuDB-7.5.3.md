## Status
* [MySQL 5.5.40 + TokuDB 7.5.3 GA Nov 2014](http://www.tokutek.com/tokudb-for-mysql/download-community/)
* [MariaDB 5.5.40 + TokuDB 7.5.3 GA Nov 2014](http://www.tokutek.com/tokudb-for-mysql/download-community/)
* [MariaDB 10.0.15 + TokuDB 7.5.3 GA Nov 2014](https://downloads.mariadb.org/mariadb/10.0.15/)
* Percona Server 5.6 + TokuDB 7.5.3 in progress.

## Primary Changes
* [DB-650 Fix error handling in join_read_first for Percona Server 5.6](https://tokutek.atlassian.net/browse/DB-650)
* [DB-730 Rebase to MySQL 5.5.40](https://tokutek.atlassian.net/browse/DB-730)
  * Bug fix for InnoDB unique secondary keys
* [DB-742 Store TokuDB version number in plugin](https://tokutek.atlassian.net/browse/DB-742)
* [DB-743 Fix MySQL crash in TC_LOG_MMAP::get_active_from_pool](https://tokutek.atlassian.net/browse/DB-743)
* [DB-744 Fix TokuDB info schema error handling for MariaDB 10](https://tokutek.atlassian.net/browse/DB-744)
* [DB-754 Rebase to MariaDB 5.5.40](https://tokutek.atlassian.net/browse/DB-754)
  * Bug fix for InnoDB unique secondary keys
* [DB-756 Fix cardinality data for partitioned TokuDB tables](https://tokutek.atlassian.net/browse/DB-756)
* [DB-757 Fix alter table analyze partition for TokuDB tables](https://tokutek.atlassian.net/browse/DB-757)
* [DB-759 alter add/drop index may break TokuDB cardinality data](https://tokutek.atlassian.net/browse/DB-759)

## Milestones
* [Tokutek JIRA Project DB Version 7.5.3](https://tokutek.atlassian.net/browse/DB/fixforversion/11207)