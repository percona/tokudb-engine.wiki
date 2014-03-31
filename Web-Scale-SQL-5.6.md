# Goals
Build a basic version of TokuDB into Web Scale SQL.

# Instructions
Build webscalesql-5.6.16 since 5.6.17 has what looks like a bison problem.

Add throw() to the madvise declaration in include/my_global.h.  Why not import this function declaration from a system header file?

Hack on storage/tokudb/hatoku_defines.h to define a basic configuration.  Is there a compile time macro that distinguishes MySQL 5.6 from Web Scale SQL 5.6? 

Enable POSIX CLOCK_REALTIME functionality for TokuDB.
```
cmake -DCMAKE_C_FLAGS=-D_XOPEN_SOURCE=500 -DBUILD_TESTING=OFF ...
```

# Questions
What the heck is -lSystem and why is it causing grief?

How do I configure ```hatoku_defines.h``` for an unpatched ```webscalesql-5.6```?

# Status
```
mysql> show table status\G;
*************************** 1. row ***************************
           Name: t
         Engine: TokuDB
        Version: 10
     Row_format: Fixed
           Rows: 4
 Avg_row_length: 5
    Data_length: 20
Max_data_length: 9223372036854775807
   Index_length: 0
      Data_free: 0
 Auto_increment: NULL
    Create_time: 2014-03-28 19:28:31
    Update_time: 2014-03-28 19:28:31
     Check_time: NULL
      Collation: latin1_swedish_ci
       Checksum: NULL
 Create_options: 
        Comment: 
```
