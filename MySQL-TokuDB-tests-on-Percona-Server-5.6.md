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