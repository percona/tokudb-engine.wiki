## Step 1: Rebase to the current version of MySQL and MariaDB

There are new versions of MySQL and MariaDB released about every 2 months.  TokuDB requires several [patches](https://github.com/Tokutek/tokudb-engine/wiki/TokuDB-Patches) to the base MySQL and MariaDB code.  So, if we want the latest and greatest MySQL and MariaDB, we have to merge our patches into their code.  The [Rebase TokuDB patches](https://github.com/Tokutek/tokudb-engine/wiki/Rebase-TokuDB-Patches) wiki describes how this is done.

## Step 2: Tag the relevant github repositories

The source for TokuDB is spread over several [github repositories](https://github.com/Tokutek/tokudb-engine/wiki/TokuDB-Repositories).  Each of these repositories is tagged with a tag chosen for the TokuDB release.  For example, the tag for ```TokuDB 7.5.5``` is ```tokudb-7.5.5```.

## Step 3: Make the release

The [make.mysql.bash](https://github.com/Tokutek/tokudb-engine/blob/master/scripts/make.mysql.bash) script is used to build TokuDB from source into a release or debug package.

The ```mysqlbuild``` parameter is used by the ```make.mysql.bash``` script to identify the git repositories and tags.  For example, ```make.mysql.bash --mysqlbuild=mysql-5.5.41-tokudb-7.5.5-linux-x86_64``` will make a community release package of ```mysql-5.5.41``` using TokuDB 7.5.5.  ```make.mysql.bash --mysqlbuild=mariadb-5.5.41-tokudb-7.5.5-debug-e-linux-x86_64``` will make an enterprise debug package of ```mariadb-5.5.41``` using TokuDB 7.5.5.

The [tokutek.make.mysql.bash](https://github.com/Tokutek/tokudb-engine/blob/master/scripts/tokutek.make.mysql.bash) script is used to build TokuDB from source into a release or debug package AND upload the packages to an Amazon S3 bucket.

The [make.mysql.release.755.bash](https://github.com/Tokutek/tokudb-build-test/blob/master/tokudb-7.5.5/make.mysql.release.755.bash) script makes the release and debug packages for all of the targets.

We make the release and debug packages on a CentOS 5 machine configured as follows:
* Build machine: mork
* Linux distro: Centos 5.9
* Compiler: gcc 4.7 in devtoolset-1.1
* Other packages necessary to build MySQL

## Step 4: Test the release

The [Testing TokuDB](https://github.com/Tokutek/tokudb-engine/wiki/Testing-TokuDB) wiki describes the overall test plan for a TokuDB release.

Test status is tracked with a spreadsheet.  Here is the [TokuDB 7.5.5 Test Status](https://docs.google.com/a/tokutek.com/spreadsheet/ccc?key=0AtINwuxBJ1gpdHZHWGFDT3RWUi1nV3d1ZXdlQW9NN0E&usp=drive_web#gid=53) spreadsheet.

## Step 5: Publish the release

Publishing the release is fairly complicated and deserves its own document.  Here it is:
* [Publish the release on www.tokutek.com](https://docs.google.com/a/tokutek.com/document/d/1T-1D9WxgMRWAVD1Fb_XQ46X8yxNGmpaMEKjS0bEwi-A/edit)

