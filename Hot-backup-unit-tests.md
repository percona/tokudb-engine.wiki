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

Run the tests with valgrind
```
ctest -D ExperimentalMemCheck
```

