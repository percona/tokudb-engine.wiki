# Goals
Build a basic version of TokuDB into Web Scale SQL.

# Instructions
Need to enable POSIX CLOCK_REALTIME functionality.
```
cmake -DCMAKE_C_FLAGS=-D_XOPEN_SOURCE=500 ...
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
