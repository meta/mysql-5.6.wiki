Every LSM table (sst file) contains data which might belong to multiple SQL indexes. To compute optimizer stats, we store the following information per index, per sst file:
- number of rows
- size of the index on disk (ie compressed)
- raw data size
- index cardinality (ie a number of distinct keys for each prefix size)

Since SST files are immutable, this data is computed once, stored in a file and is never changed again. Since a single index is split among multiple sst files, MyRocks merges per-index stats of all files to come up with a global index statistics. Ie, every time a file is saved, its stats are added to global per-index stats. Every time a file is dropped, its stats are deducted from per index stats. It is possible to recreate stats for all indexes in a table through analyze table statement.

To approximate a number of records between two keys, MyRocks gets an approximate data size between such two keys. Then, this gets divided by the on-disk data size of the entire table and multiplied by the total number of rows.

Memtable-only indexes.

Adding stats for the same index from different files is a good approximation, but has some issues.