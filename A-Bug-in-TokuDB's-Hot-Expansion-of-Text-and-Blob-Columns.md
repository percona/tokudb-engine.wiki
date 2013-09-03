# A Bug in TokuDB's Hot Expansion of Text and Blob Columns

Some of our customers were seeing MySQL server crashes.  The stack traces in the MySQL error log showed a SIGSEGV in the Protocol::net_store_data function, which is used by MySQL to send a result set of a query to the MySQL client. Some investigation showed that these crashes occurred on TokuDB tables which a test column type was expanded.  Something was wrong with TokuDB's hot text column expansion.

## The Bug

## The Bug Fix
