## Rebase TokuDB Patches
This wiki describes one method add TokuDB patches to the latest MySQL or MariaDB.

Step 1: Import the new MySQL version into our repository.  For example, we import MySQL 5.5.37 into the mysql-5.5 repository.
```
git clone git@github.com:Tokutek/mysql-5.5
cd mysql-5.5
git checkout --orphan mysql-5.5.37
git rm -rf .
tar xzf ~/mysql-5.5.37.tar.gz
git add --all
git commit
```  T

Step 2: Get the reverse commit id list from the previous version.  This list will be used to apply the commit id's to the new version.
```
git log --reverse >../commits.log
git log -—reverse | egrep ^commit | awk '{print $2}' >commits
```

Step 3: Edit out the commit id's that already occurred.  

Step 4: Build a debug environment.
```
make.mysql.debug.env.bash --mysql=mysql-5.5.37
```


Step 6: Apply commits from the previous MySQL version onto the new MySQL version.  The follow script cherry picks commit id's from the commit list onto the new MySQL version and runs builds the code.
```
$ cat apply.bash
#!/usr/bin/env bash

if [ $# != 1 ] ; then exit 1; fi
mysql=$1

cp commits new.commits
for c in $(cat commits | egrep -v ^#); do
    echo $c
    if [ $c = stop ] ; then exit 0; fi
    sed -e"1,\$s/\($c\)/#\1/" -i new.commits

    pushd $mysql
    if [ $? != 0 ] ; then exit 1; fi
    echo git cherry-pick $c
    git cherry-pick $c >../cherry.out 2>&1
    if [ $? != 0 ] ; then exit 1; fi
    popd

    pushd build
    echo make -j4
    make -j4 >../build.out 2>&1
    if [ $? != 0 ] ; then exit 1; fi    
    popd
done
```

```
apply.bash mysql-5.5.37
echo $?
```

Step 7: Fixup any merge conflicts or build errors.  Goto step 6.

Step 8: Push commits to github.
