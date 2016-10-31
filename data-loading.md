Default MyRocks configurations are optimized for short transactions, and not optimized for data loading. MyRocks has a couple of special session variables to speed up data loading dramatically.

* Creating Secondary Indexes

When loading data into empty tables, it is highly recommended to drop all secondary indexes first, then loading data, and adding all secondary indexes after finishing loading data. MyRocks has a feature called "Fast Secondary Index Creation". Fast Secondary Index Creation is automatically used when executing CREATE INDEX or ALTER TABLE ... ADD INDEX. With Fast Secondary Index Creation, the secondary index entries are directly written to bottommost RocksDB levels and bypassing compactions. This significantly reduces total write volume and CPU time for decompressing and compressing data on higher levels.

* Loading Data

As described above, loading data is highly recommended for tables with Primary Key only (No Secondary Indexes), and add all secondary indexes after loading data.

When loading data into MyRocks tables, there are two recommended session variables.
```
SET session sql_log_bin=0;
SET session rocksdb_bulk_load=1;
```

sql_log_bin=0 avoids writing to binary logs.

With rocksdb_bulk_load=1, MyRocks enters special mode to write all inserts into bottommost RocksDB levels, and skips writing data into MemTable and following compactions. This is very efficient way to load data.
To use MyRocks bulk load feature, the original data must be sorted by primary key.

rocksdb_bulk_load consists of two different session variables -- rocksdb_skip_unique_check and rocksdb_commit_in_the_middle. By default all of these parameters are disabled. You can enable one by one depending on your requirements.

If rocksdb_skip_unique_check is enabled, MyRocks skips unique constraint checking. In other words, you have to make sure by yourself that source data doesn't break unique constraint. If violating unique constraint, older rows are silently overwritten by newer rows with the same key. REPLACE and INSERT ON DUPLICATE KEY UPDATE statements are not allowed with this option (errors are returned).

If rocksdb_commit_in_the_middle is enabled, MyRocks implicitly commits every rocksdb_bulk_load_size records (default is 1,000). If your data loading fails in the middle of the statement (LOAD DATA or bulk INSERT), rows are not entirely rolled back, but some of rows are stored in the table. To restart data loading, you'll need to truncate the table and loading data again.

If you are loading large data without enabling rocksdb_skip_unique_check and rocksdb_commit_in_the_middle, please make sure transaction size is small enough. All modifications of the ongoing transactions are kept in memory.