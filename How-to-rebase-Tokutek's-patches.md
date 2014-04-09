## How to rebase Tokutek's patches

Get the reverse commit list from the previous version
```
git log -—reverse | egrep ^commit | awk '{print $2}' >commits
```

Edit out the commits that already occurred

Build a debug environment
```
make.mysql.debug.env.bash --mysql=mysql-5.5.37
```

Hack out all build options from ```hatoku_defines.h```.