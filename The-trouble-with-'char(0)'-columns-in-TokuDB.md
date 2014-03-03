What good is a zero length character column in MySQL?  If it is nullable, then it can at least store one bit.  If it is not nullable, then the value for this column in all rows is a null string.  IMO, not very useful.  However, the MySQL reference manual says that there are valid uses for such a column, so TokuDB should support it. Unfortunately, this was not the case.

An RQG trial generated a table with a 'char(0)' column and caused TokuDB to crash when executing an alter table statement that drops the column.  The reason for the crash is related to the layout of the values of a row.  TokuDB stores all of the fixed length columns first, followed by the variable length columns, and finally followed by the blob columns.

This layout was chosen to optimize access to the fixed length columns.  Access for fixed length columns is fast because their offsets are computed when the table is opened and are the same for every row in the table.  

TokuDB assumed that all fixed length fields have a length GREATER than zero.  Because of this, TokuDB would classify a zero length char column as a blob.  This classification failure caused the crash.

TokuDB now computes a type for all of the columns in the table when the table is opened.  Fixed length columns  can now have zero length, so the row encoders and decodes work correctly.
