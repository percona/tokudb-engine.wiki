## Status
TokuDB 7.5.6 GA in Percona Server 5.6.23
TokuDB 7.5.6 GA in MariaDB 10.0.19

## Notable changes
* [DB-808](https://tokutek.atlassian.net/browse/DB-808) Remove prepare log sync when sync log period > 0
* [DB-813](https://tokutek.atlassian.net/browse/DB-813) Make analyze interruptible when lots of garbage in the tree
* [DB-814](https://tokutek.atlassian.net/browse/DB-814) Fix crash due to use of invalid transaction object
* [DB-817](https://tokutek.atlassian.net/browse/DB-817) Duplicate savepoint names can crash tokudb
* [FT-636](https://tokutek.atlassian.net/browse/FT-636) Add garbage analysis to tokuftdump

## Milestones
* [Tokutek JIRA Project DB Version 7.5.6](https://tokutek.atlassian.net/browse/DB/fixforversion/12000)
* [Tokutek JIRA Project FT Version 7.5.6](https://tokutek.atlassian.net/browse/FT/fixforversion/12200)