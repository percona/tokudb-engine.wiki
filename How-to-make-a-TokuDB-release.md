## Step 1: Rebase to the current version of MySQL and MariaDB

There are new versions of MySQL and MariaDB released about every 2 months.  TokuDB requires several [patches](https://github.com/Tokutek/tokudb-engine/wiki/TokuDB-Patches) to the base MySQL and MariaDB code.  So, if we want the latest and greatest MySQL and MariaDB, we have to merge our patches into their code.  The [Rebase TokuDB patches](https://github.com/Tokutek/tokudb-engine/wiki/Rebase-TokuDB-Patches) wiki describes how this is done.

## Step 2: Tag the relevant github repositories

The source for TokuDB is spread over several [TokuDB github repositories](https://github.com/Tokutek/tokudb-engine/wiki/TokuDB-Repositories).  Each of these repositories is tagged with the tag chosen for the TokuDB release.  For example, the tag for ```TokuDB 7.5.5``` is ```tokudb-7.5.5```.

## Step 3: Make the release and debug packages

Build machine configuration
* Build machine: mork
* Linux distro: Centos 5.9
* Compiler: devtoolset-1.1
* Other packages necessary to build MySQL

## Step 4: Test the release and debug packages

## Step 5: [Publish the release on www.tokutek.com](https://docs.google.com/a/tokutek.com/document/d/1T-1D9WxgMRWAVD1Fb_XQ46X8yxNGmpaMEKjS0bEwi-A/edit)

