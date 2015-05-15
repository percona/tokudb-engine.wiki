# Status
* TokuDB 7.5.7 GA in Percona Server 5.6.24 72.2
* TokuDB 7.5.7 GA in MySQL 5.5.41 and MariaDB 5.5.41 from Tokutek

# Notable Changes
* [DB-811](https://tokutek.atlassian.net/browse/DB-811) Fix lock tables problem that can break tokudb data
* [DB-823](https://tokutek.atlassian.net/browse/DB-823) Lock tables may cause alter table copy to fail due to missing transaction
* [DB-829](https://tokutek.atlassian.net/browse/DB-829) Make queries on I_S.tokudb_fractal_tree_info robust WRT errors
* [DB-832](https://tokutek.atlassian.net/browse/DB-832) Include the transaction start time in the tokudb_trx table
* [DB-833](https://tokutek.atlassian.net/browse/DB-833) Print progress of transaction commits and aborts during recovery
* [DB-834](https://tokutek.atlassian.net/browse/DB-834) Report corrupt index name when check fails
* [FT-646](https://tokutek.atlassian.net/browse/FT-646) Improve verify error messages for errors in basement nodes
* [FT-647](https://tokutek.atlassian.net/browse/FT-647) Fix double memory free crash during mysql shutdown

# Milestones
* [DB Version 7.5.7 JIRA Issues](https://tokutek.atlassian.net/projects/DB/versions/12300)
* [FT Version 7.5.7 JIRA Issues](https://tokutek.atlassian.net/projects/FT/versions/12400)