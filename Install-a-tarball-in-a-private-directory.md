```
# Download
wget https://s3.amazonaws.com/tokudb-7.1.6/mysql-5.5.37-tokudb-7.1.6-linux-x86_64.tar.gz
wget https://s3.amazonaws.com/tokudb-7.1.6/mysql-5.5.37-tokudb-7.1.6-linux-x86_64.tar.gz.md5

# Verify checksum
md5sum --check mysql-5.5.37-tokudb-7.1.6-linux-x86_64.tar.gz.md5

# Untar the release
tar xzf mysql-5.5.37-tokudb-7.1.6-linux-x86_64.tar.gz

cd mysql-5.5.37-tokudb-7.1.6-linux-x86_64

# Install
scripts/mysql_install_db --defaults-file=MY_DEFAULTS_FILE_HERE

# Run
bin/mysqld_safe --defaults-file=MY_DEFAULTS_FILE_HERE &

```