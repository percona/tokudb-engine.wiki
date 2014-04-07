## Build a binary tarball from Tokutek's github repositories

### Release
```
mkdir tokudb-7.1.5-build-release
cd tokudb-7.1.5-build-release
~/github/tokudb-engine/scripts/make.mysql.bash --mysqlbuild=mysql-5.5.36-tokudb-7.1.5-linux-x86_64
```
### Debug
```
mkdir tokudb-7.1.5-build-debug
cd tokudb-7.1.5-build-debug
~/github/tokudb-engine/scripts/make.mysql.bash --mysqlbuild=mysql-5.5.36-tokudb-7.1.5-debug-linux-x86_64
```
