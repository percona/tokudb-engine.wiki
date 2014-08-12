## Status
GA May 2014

## Milestones
https://github.com/Tokutek/tokudb-engine/issues?q=milestone%3A%22tokudb+7.1.6%22+is%3Aclosed

https://github.com/Tokutek/mysql-5.5/issues?q=milestone%3A%22tokudb+7.1.6%22+is%3Aclosed

https://github.com/Tokutek/mariadb-5.5/issues?q=milestone%3A%22tokudb+7.1.6%22+is%3Aclosed

https://github.com/Tokutek/ft-index/issues?q=milestone%3A%22tokudb+7.1.6%22+is%3Aclosed

## Changes
[mariadb-5.5    #52 MariaDB 5.5.37 rebase](https://github.com/Tokutek/mariadb-5.5/issues/52)

[mysql-5.5      #29 MySQL 5.5.37 rebase](https://github.com/Tokutek/mysql-5.5/issues/29)

[mysql-5.5      #34 RQG temporal replication caused crash in TokuDB](https://github.com/Tokutek/mysql-5.5/issues/34)

[tokudb-engine #110 replace into replication bug](https://github.com/Tokutek/tokudb-engine/issues/110)

[tokudb-engine #133 unique secondary key overlocking](https://github.com/Tokutek/tokudb-engine/issues/133)

[tokudb-engine #200 MDEV-5646 analyze table may crash](https://github.com/Tokutek/tokudb-engine/issues/200)

[tokudb-engine #202 MDEV-5932 wrong result for create table select](https://github.com/Tokutek/tokudb-engine/issues/202)

[tokudb-engine #209 open table stall due to lots of deletes in the tree](https://github.com/Tokutek/tokudb-engine/issues/209)

[tokudb-engine #210 sql bench test insert performance regression](https://github.com/Tokutek/tokudb-engine/issues/210)

[tokudb-engine #212 MDEV-4533 delete ignore and row replication](https://github.com/Tokutek/tokudb-engine/issues/212)

[tokudb-engine #213 i_s_tokudb_lock_waits_released test sometimes fails](https://github.com/Tokutek/tokudb-engine/issues/213)

[tokudb-engine #217 MDEV-5595 slow point query with deleted key](https://github.com/Tokutek/tokudb-engine/issues/217)

[tokudb-engine #218 MDEV-6162 Incorrect use of rw locks](https://github.com/Tokutek/tokudb-engine/issues/218)

[ft-index      #217 Change table open cost from O(n) to O(log n)](https://github.com/Tokutek/ft-index/issues/217)

[ft-index      #218 Bound point query fractal tree search](https://github.com/Tokutek/ft-index/issues/218)

[ft-index      #232 Fix impossibly long index creation time due to deleted rows at the left edge of the tree](https://github.com/Tokutek/ft-index/issues/232)

## Compatibility
TokuDB 7.1.6 uses file format version 25.  Upgrade after a dirty shutdown of TokuDB 7.1.5 is supported.  Upgrade after a clean shutdown of versions prior to TokuDB 7.1.5 is required.

TokuDB 7.1.5 uses file format version 25.  Upgrade after a clean shutdown of prior versions is required.

TokuDB 7.1.0 through TokuDB 7.0.1 use file format version 24.  Upgrade after a clean shutdown of versions prior to TokuDB 7.0 is required.


