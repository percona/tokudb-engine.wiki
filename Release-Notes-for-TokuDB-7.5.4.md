## Status
* Percona Server 5.6.22 71.0 + TokuDB 7.5.4 GA
* MariaDB 10.0.16 + TokuDB 7.5.4 in progress

## Major changes
* [DB-775](https://tokutek.atlassian.net/browse/DB-775) Use binlog group commit for TokuDB on 5.6
* [DB-785](https://tokutek.atlassian.net/browse/DB-785) Use binlog group commit for TokuDB on MariaDB
* [FT-633](https://tokutek.atlassian.net/browse/FT-633) Lock retry on an invalid lock request can hang the thread/process
* [FT-635](https://tokutek.atlassian.net/browse/FT-635) Add a status variable for deleted leaf entries skipped during a range scan

## Milestones
* [Tokutek JIRA Project DB Version 7.5.4](https://tokutek.atlassian.net/browse/DB/fixforversion/11400)
* [Tokutek JIRA Project FT Version 7.5.4](https://tokutek.atlassian.net/browse/FT/fixforversion/11800)