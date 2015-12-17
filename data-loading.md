If you are going to load large volume of data into tables that are not used by anybody else, enabling a special session variable "rocksdb_bulk_load" is highly recommended.

```
mysql> SET session rocksdb_bulk_load=1;
mysql> LOAD DATA LOCAL INFILE ...
```

With rocksdb_bulk_load enabled, MyRocks inserts rows as follows.
* Skips unique constraint checking. In other words, you have to make sure by yourself that source data doesn't break unique constraint. If violating unique constraint, older rows are silently overwritten by newer rows with the same key.
* Implicitly commits every rocksdb_bulk_load_size records (default is 1,000). If your data loading fails in the middle of the statement (LOAD DATA or bulk INSERT), rows are not entirely rolled back, but some of rows are stored in the table. To restart data loading, you'll need to truncate the table and loading data again.


If you are loading large data without enabling rocksdb_bulk_load, please make sure transaction size is small enough. All modifications of the ongoing transactions are kept in memory.