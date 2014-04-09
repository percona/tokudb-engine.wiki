## Rebase TokuDB Patches
This wiki describes one method add TokuDB patches to the latest MySQL or MariaDB.

Step 1: Get the reverse commit list from the previous version.
```
git log -—reverse | egrep ^commit | awk '{print $2}' >commits
```

Step 2: Edit out the commits that already occurred.  

Step 3: Build a debug environment.
```
make.mysql.debug.env.bash --mysql=mysql-5.5.37
```

Step 4: Hack out all build options from ```hatoku_defines.h```.


Step 5: Apply commits from the previous MySQL version onto the new MySQL version.  The follow script cherry picks commit id's from the commit list onto the new MySQL version and runs builds the code.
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

Step 6: Fixup any merge conflicts or build errors.  Goto step 5.

Step 7: Push commits to github.
