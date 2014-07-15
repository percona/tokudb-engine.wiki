## Introduction
The TokuDB bulk fetch algorithm speeds up fractal tree range scans by returning multiple rows per tree search rather than a single row.  This amortizes the cost of a fractal tree search over several rows.  We have observed a speedup of between 2x and 5x when using bulk fetch compared to not using it.

## Use Cases

## Implementation

