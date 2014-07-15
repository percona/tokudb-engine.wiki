# Bulk Fetch

The bulk fetch algorithm used within TokuDB amortizes the cost of a fractal tree search by returning multiple rows per tree search.  This algorithm is used to speed up fractal tree range scans.  We have observed a speedup of between 2x and 5x when using bulk fetch compared to not using it.

## Select

## Select on partitioned tables

## Create Select

## Insert Select

## Delete

## Update
