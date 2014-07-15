## Introduction
The TokuDB bulk fetch algorithm speeds up fractal tree range scans by returning multiple rows per tree search rather than a single row.  This amortizes the cost of a fractal tree search over several rows.  We have observed a speedup of between 2x and 5x when using bulk fetch compared to not using it.

## Use Cases
Simple select (like ```select * from s where ...```)

Create select (like ```create table t as select * from s where ...```)

Insert select (like ```insert into t select * from s where ...```)

Range delete (like ```delete from t where ...```)

Range update (like ```update t set ... where ...```)

## Partitioned tables

## Index and range scans

## Implementation

