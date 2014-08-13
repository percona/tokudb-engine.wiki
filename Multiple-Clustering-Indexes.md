## Feature Summary
Covering indexes can result in orders of magnitude performance improvements for queries. [Bradley's presentation on covering indexes](http://www.tokutek.com/2009/05/covering_indexes_orders_of_magnitude_improvements/) describes what a covering key is, how it can effect performance, and why it works.  However, the definition of covering indexes can get cumbersome since MySQL limits the number of columns in a key to 16 (32 on MariaDB).  

Tokutek introduced multiple clustering indexes into MySQL to address these problems.  Zardosht describes the [multiple clustering indexes](http://www.tokutek.com/2009/05/introducing_multiple_clustering_indexes) feature and
[how clustering indexes differ from covering i[User interface](https://github.com/Tokutek/tokudb-engine/wiki/Multiple-Clustering-Indexes-User-Interface)[User interface](https://github.com/Tokutek/tokudb-engine/wiki/Multiple-Clustering-Indexes-User-Interface)ndexes](http://www.tokutek.com/2009/05/clustering_indexes_vs_covering_indexes).  Zardosht also describes the [query versus update tradeoffs](http://www.tokutek.com/2009/06/how_clustering_indexes_sometimes_help_update_and_delete_performance/) that exist with clustering indexes.

TokuDB now runs in MySQL 5.5, MariaDB 5.5, Percona Server 5.6, and MariaDB 10. Multiple clustering indexes are supported on all of these platforms.  However, the user interface for clustering indexes is slightly different.  We describe the differences here.

## User Interface
[User interface](https://github.com/Tokutek/tokudb-engine/wiki/Multiple-Clustering-Indexes-User-Interface)

## Blogs

## Implementation