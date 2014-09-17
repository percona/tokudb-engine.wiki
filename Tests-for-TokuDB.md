***
## Air traffic ontime test

The [run.atc.ontime.bash](https://github.com/Tokutek/tokudb-build-test/blob/master/run.atc.ontime.bash) script loads air traffic onetime data into a MySQL database, checks the tables for correctness after the load, runs some queries on the data, and compares the result sets to the expected result sets.

The test expects that a mysql build is installed in '/usr/local' and that mysqld is running on unix socket '/tmp/mysql.sock'.  There are command line arguments that control
* whether or not the loader is used to load the data (tokudb_prelock_empty),
* whether or not the loader compresses intermediate files (tokudb_load_save_space),
* the compression algorithm used for the table (tokudb_row_format),
* the amount of memory used for the loader (tokudb_loader_memory_size).

See the [atc.readme](https://github.com/Tokutek/tokudb-build-test/blob/master/atc.readme) for more details.

Expected results: test passes with reasonable query times.

Future work
* Run the test with various combinations of compression and loader memory.
* Check query times

***
## Fractal tree unit tests
The fractal tree unit tests verify the fractal tree code.

Get the code
```
git clone -b ID git@github.com:Tokutek/ft-index ft-index
git clone -b ID git@github.com:Tokutek/jemalloc ft-index/third_party/jemalloc
```

Build the code
```
cmake -DCMAKE_BUILD_TYPE=Release ../ft-index
make -j8
```

Run tests
```
ctest -j8 >ctest.out
```

Expected results: all test should pass except
* [FT-285](https://tokutek.atlassian.net/browse/FT-285)
* [FT-286](https://tokutek.atlassian.net/browse/FT-286)
* A bunch of helgrind and drd tests

Run tests with valgrind
```
ctest -j8 -D ExperimentalMemCheck >ctest.valgrind.out
```

Expected results:  all tests pass except
* [FT-285](https://tokutek.atlassian.net/browse/FT-285)
* [FT-286](https://tokutek.atlassian.net/browse/FT-286)

***
## Fractal tree stress tests
Get the data files
```
svn checkout --depth immediates https://svn.tokutek.com/tokudb
cd svn.tokutek.com/tokudb/tokudb.data
svn up --depth infinity 
```

Get the code
```
git clone -b ID git@github.com:Tokutek/ft-index ft-index
git clone -b ID git@github.com:Tokutek/jemalloc ft-index/third_party/jemalloc
```

Start the stress tests
```
../ft-index/scripts/run.stress-tests.py --cc=gcc --cxx=g++ --log=$PWD/run.stress-tests.log --savedir=$PWD/savedir-logs --email=prohaska@tokutek.com --branch=tokudb-7.5.0-rc2 -j 8 --tokudb_data=$HOME/svn.tokutek.com/tokudb//tokudb.data --run_upgrade --double_upgrade --old_environments_dir=$HOME/svn.tokutek.com/tokudb/tokudb.data/old-stress-test-envs --add_old_version=4.2.0 --add_old_version=5.0.8 --add_old_version=5.2.7 --add_old_version=6.0.0 --add_old_version=6.1.0 --add_old_version=6.5.1 --add_old_version=6.6.3 --add_old_version=7.1.6
```

Monitor the stress tests
```
watch "date; echo; awk '\$1 ~ /PASSED/ { pass[\$3] += 1 } /FAILED/ { fail[\$3] += 1 } END { print \"PASSED\"; for (k in pass) { print \"\\t\", k,"FAILED\"; for (k in fail) { print \"\\t\", k, fail[k] } }' run.stress-tests.log; echo; echo; grep '^FAILED' run.stress-tests.log | tac | head -n15"
```

Expected results: all tests pass.

***
## Hot Backup unit tests
Get the code
```
git clone -b ID git@github.com:Tokutek/backup-enterprise
```

Build it
```
mkdir backup-enterprise/backup/build
pushd backup-enterprise/backup/build
cmake ..
make
```

Run the tests
```
ctest
```

Expected results
```
Hey, there are failures on CentOS 5 and Ubuntu 14.
```

***
## Hot Backup
TODO

***
## Hot Indexing
TODO

***
## iibench and check table

[run.iibench.bash](https://github.com/Tokutek/tokudb-build-test/blob/master/run.iibench.bash)

***
## iibench performance
TODO

## MySQL TokuDB tests on MySQL and MariaDB 5.5

The [run.mysql.tests.bash](https://github.com/Tokutek/tokudb-build-test/blob/master/run.mysql.tests.bash) script runs all of the mysql test suites including the TokuDB test suites.  This script only works for MySQL 5.5 and MariaDB 5.5.

The test expects that a mysql build is installed in '/usr/local'.  This location can be overridden by a command line argument.  The test runs all of the mysql test suites that it finds in the 'mysql-test' directory.

The test results are stored in Tokutek's subversion source control system.

Expected results: all tests pass.

***
## MySQL TokuDB tests on Percona Server 5.6

The [run.mysql.tokudb.tests.bash](https://github.com/Tokutek/tokudb-percona-server-5.6/blob/master/run.mysql.tokudb.tests.bash) script runs all of the TokuDB tests on a Percona Server build. 

The script is run from the mysql test directory.
```
cd mysql-test
run.mysql.tokudb.test.bash
``` 

The test results are stored in a bunch of files suffixed with '.out'.  The 
```
egrep 'Completed:' *.out
``` 
command gets a summary of the test results.

***
## MySQL TokuDB tests with Valgrind

The [run.mysql.tokudb.tests.with.valgrind.bash](https://github.com/Tokutek/tokudb-percona-server-5.6/blob/master/run.mysql.tokudb.tests.with.valgrind.bash) script runs all of the TokuDB tests on a Percona Server build with mysqld running under valgrind.  The Percona Server build should be compiled with the debug and valgrind flags.  The big tests are not run since they take too long.  Without the big tests, this script takes about 8 hours to run.

The script is run from the mysql test directory.https://code.launchpad.net/sysbench
```
cd mysql-test
run.mysql.tokudb.tests.with.valgrind.bash
```

The test results are stored in a bunch of files suffixed with '.valgrind.out'.  The
```
egrep 'Completed:|valgrind_report' *.valgrind.out
```
command gets a summary of the test results.

## MySQL TokuDB tests on Maria 10

The [run.mysql.tokudb.tests.bash](https://github.com/Tokutek/tokudb-mariadb-10.0/blob/master/run.mysql.tokudb.tests.bash) script runs all of the TokuDB tests on a MariaDB 10.0 build.

The script is run from the mysql test directory.
```
cd mysql-test
run.mysql.tokudb.tests.with.valgrind.bash
```

The test results are stored in a bunch of files suffixed with '.out'.  The 
```
egrep 'Completed:' *.out
``` 
command gets a summary of the test results.

***
## Replication
TODO

***
## RQG

[RQG](https://launchpad.net/randgen)

***
## Sqlbench

The [run.sql.bench.bash](https://github.com/Tokutek/tokudb-build-test/blob/master/run.sql.bench.bash) script runs all of the sql bench tests with TokuDB.  

The primary reason for running these tests with TokuDB is to expose TokuDB to a wide range of SQL statements.  Historically, running these tests have exposed several bugs in the TokuDB storage engine.  Another reason for running these tests with TokuDB is to find performance changes between different versions of TokuDB software.   Unfortunately, the database sizes are small compared to the size of memory so these tests measure in memory performance.

The test expects that a mysql build is installed in '/usr/local' and that mysqld is running on unix socket '/tmp/mysql.sock'.  The install location and socket name can be overridden by a command line argument.  The test runs all of the tests that it finds in the 'sql-bench' directory.

The test results are stored in Tokutek's subversion source control system.

Expected results:  all tests pass.

Future work
* The sql bench test times could be compared with other releases.

***
## Sysbench

[sysbench](https://code.launchpad.net/sysbench)

***
## TokuDB storage engine tests
The TokuDB storage engine tests verify some of the internal TokuDB storage engine components.

Build
```
git clone -b ID git@github.com:Tokutek/tokudb-engine
git clone -b ID git@github.com:Tokutek/ft-index
mkdir ft-index/build.debug ft-index/install.debug
pushd ft-index/build.debug
cmake -DCMAKE_BUILD_TYPE=Debug -DCMAKE_INSTALL_PREFIX=../install.debug ..
make install
```

Run tests
```
pushd tokudb-engine/storage/tokudb
ln -s ../../../ft-index
cd tests
make check
```

Expected results: all tests pass.

***
## TPC-C

[TPC-C](http://www.tpc.org/tpcc/default.asp)

[tpcc-mysql](https://code.launchpad.net/~percona-dev/perconatools/tpcc-mysql)

***
## TPC-H load and check test

The [run.tpch.bash](https://github.com/Tokutek/tokudb-build-test/blob/master/run.tpch.bash) script loads a [TPC-H](http://www.tpc.org/tpch/default.asp) database of a given scale factor, checks the table for correctness, dumps the table, and compares the dump to a dump of the same database that was stored in InnoDB.  The test also builds a clustering index on the 'lineitem' table.

The test expects that a mysql build is installed in '/usr/local' and that mysqld is running on unix socket '/tmp/mysql.sock'.  There are command line arguments that control
* whether or not the loader is used to load the data (tokudb_prelock_empty),
* whether or not the loader compresses intermediate files (tokudb_load_save_space),
* the compression algorithm used for the table (tokudb_row_format),
* the amount of memory used for the loader (tokudb_loader_memory_size).

The test results are stored in Tokutek's subversion source control system.

See the [tpch.readme](https://github.com/Tokutek/tokudb-build-test/blob/master/tpch.readme) for more details.

Expected results: all tests pass.

Future work
* There are a set of data warehouse like queries that can be run on the TPC-H database.  We do not run these queries because
  * the MySQL query optimizer does not always generate a good plan for the query,
  * MySQL does no query parallelization, so the execution time is huge.
* We can run the queries on small scale TPC-H databases and compare the results to the expected result set.
* We can compare the table load times with the load times of previous test runs.

***
## Upgrade
TODO

***
## Automation
TODO

[run.ps.tests.bash](https://github.com/Tokutek/tokudb-build-test/blob/master/tokudb-7.1.8/run.ps.tests.bash)