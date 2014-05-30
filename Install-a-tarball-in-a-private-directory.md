```
wget https://s3.amazonaws.com/tokudb-7.1.6/mysql-5.5.37-tokudb-7.1.6-linux-x86_64.tar.gz
wget https://s3.amazonaws.com/tokudb-7.1.6/mysql-5.5.37-tokudb-7.1.6-linux-x86_64.tar.gz.md5

md5sum --check mysql-5.5.37-tokudb-7.1.6-linux-x86_64.tar.gz.md5

tar xzf mysql-5.5.37-tokudb-7.1.6-linux-x86_64.tar.gz

cd mysql-5.5.37-tokudb-7.1.6-linux-x86_64

scripts/mysql_install_db --defaults-file=MY_DEFAULTS_FILE_HERE

bin/mysqld_safe --defaults-file=MY_DEFAULTS_FILE_HERE &

```