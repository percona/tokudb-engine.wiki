## Status
* [MySQL 5.5.39 TokuDB 7.5.0 GA](http://www.tokutek.com/products/tokudb-for-mysql/)
* [MariaDB 5.5.39 TokuDB 7.5.0 GA](http://www.tokutek.com/products/tokudb-for-mysql/)
* [MariaDB 10.0.14 TokuDB 7.5.0 GA](https://downloads.mariadb.org/mariadb/10.0.14/)

## Changes

* Rebase MySQL 5.5.39
  * https://tokutek.atlassian.net/browse/DB-621
* Rebase MariaDB 5.5.39
  * https://tokutek.atlassian.net/browse/DB-574
* Multiple directory hot backup
  * https://tokutek.atlassian.net/browse/DB-723
* Speed up selects with bulk fetch
  * [Slow select problem description in MDEV-5255](https://mariadb.atlassian.net/browse/MDEV-5255)
  * [Bulk fetch design](https://github.com/Tokutek/tokudb-engine/wiki/Bulk-Fetch)
  * https://tokutek.atlassian.net/browse/DB-498
  * https://tokutek.atlassian.net/browse/DB-499
  * https://tokutek.atlassian.net/browse/DB-505
* Speed up deletes with bulk fetch
  * https://tokutek.atlassian.net/browse/DB-311
  * https://tokutek.atlassian.net/browse/DB-500
* Simplify using the TokuDB information schema tables
  * https://tokutek.atlassian.net/browse/DB-703
  * https://tokutek.atlassian.net/browse/DB-704
  * https://tokutek.atlassian.net/browse/DB-712
  * https://tokutek.atlassian.net/browse/DB-718
* Fractal tree improvements
  * https://tokutek.atlassian.net/browse/DB-471
  * https://tokutek.atlassian.net/browse/DB-474
  * https://tokutek.atlassian.net/browse/DB-485
  * https://tokutek.atlassian.net/browse/FT-312
  * https://tokutek.atlassian.net/browse/FT-584
  * https://tokutek.atlassian.net/browse/FT-590
    * https://mariadb.atlassian.net/browse/MDEV-6455
* Dirty upgrade
  * [Dirty upgrade description](https://github.com/Tokutek/tokudb-engine/wiki/Dirty-Upgrade)
  * https://tokutek.atlassian.net/browse/DB-702
    * https://mariadb.atlassian.net/browse/MDEV-6173
* Read free replication
  * [Read free replication description](https://github.com/Tokutek/tokudb-engine/wiki/Replication-Slave-Performance-on-TokuDB)
  * https://tokutek.atlassian.net/browse/DB-714
* XA recovery
  * [MySQL tc-heuristic-recover bug description](http://bugs.mysql.com/bug.php?id=70860)
  * https://tokutek.atlassian.net/browse/DB-722
  * https://tokutek.atlassian.net/browse/FT-308
* Add tokudb_support_xa system variable
  * https://tokutek.atlassian.net/browse/DB-310
  * https://tokutek.atlassian.net/browse/DB-594
* Use jemalloc 3.6.0
  * https://tokutek.atlassian.net/browse/DB-716

## Milestones
* https://tokutek.atlassian.net/browse/DB/fixforversion/10633/?selectedTab=com.atlassian.jira.jira-projects-plugin:version-issues-panel
* https://tokutek.atlassian.net/browse/FT/fixforversion/10500/?selectedTab=com.atlassian.jira.jira-projects-plugin:version-issues-panel