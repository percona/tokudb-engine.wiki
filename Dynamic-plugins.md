Dynamic plugins do not work in MySQL.

1. Hack the example storage engine to create a file for each table and to unlink the file when the table is deleted.

2. Startup MySQL and install the example storage engine.

3. Create a table.
```
create table test.t (id int) engine=example;
```

There should be a file ```t.frm``` and a file ```t``` in the ```test``` directory.

4. Drop the table.  All of the files in the ```test``` directory are removed.

5. 