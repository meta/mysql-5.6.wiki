Default MyRocks configurations are optimized for short transactions, and not optimized for data loading. MyRocks has a couple of special configuration parameters to speed up data loading dramatically.

If there is no other database client accesses to the instance (i.e. initial data loading), the following my.cnf parameters are useful to make data loading faster.
```
rocksdb_skip_unique_check=1
rocksdb_commit_in_the_middle=1
rocksdb_write_disable_wal=1
rocksdb_max_background_flushes=40
rocksdb_max_background_compactions=40
rocksdb_default_cf_options=(in addition to existing parameters); write_buffer_size=128m;level0_file_num_compaction_trigger=4;level0_slowdown_writes_trigger=256;level0_stop_writes_trigger=256;max_write_buffer_number=16;memtable=vector:1024
rocksdb_override_cf_options=(in addition to existing parameters);__system__={memtable=skip_list:16}
```

These configurations are very optimized for data loading (LOAD DATA or INSERT with many rows), but not optimized for regular SELECT/UPDATE/DELETE statements. Also, the instance will lose some data if mysqld gets crashed. If you fail to load data in the middle, it is recommended to clean up the instance and restart data loading from the beginning.

After loading data, cleanly shutdown the instance and restart mysqld with normal configurations.

If rocksdb_skip_unique_check is enabled, MyRocks skips unique constraint checking. In other words, you have to make sure by yourself that source data doesn't break unique constraint. If violating unique constraint, older rows are silently overwritten by newer rows with the same key. REPLACE and INSERT ON DUPLICATE KEY UPDATE statements are not allowed with this option (errors are returned).

If rocksdb_commit_in_the_middle is enabled, MyRocks implicitly commits every rocksdb_bulk_load_size records (default is 1,000). If your data loading fails in the middle of the statement (LOAD DATA or bulk INSERT), rows are not entirely rolled back, but some of rows are stored in the table. To restart data loading, you'll need to truncate the table and loading data again.

If you are loading large data without enabling rocksdb_skip_unique_check and rocksdb_commit_in_the_middle, please make sure transaction size is small enough. All modifications of the ongoing transactions are kept in memory.