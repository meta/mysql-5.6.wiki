# Server Variables
A large number of the parameters which can be used to tune RocksDB have been exported out as server variables through the MyRocks storage engine. In addition, some parameters can be enabled to help speed up loading and creating new MyRocks tables for testing.

The following is a list of parameters which MyRocks currently supports.

* **rocksdb** : Enables or disables the MyRocks plugin.
* **rocksdb-WAL-size-limit-MB** : Sets the limit on the total size of the archived write ahead log (WAL) files.
* **rocksdb-WAL-ttl-seconds** : Sets a limit on the max time an archived WAL file is retained.
* **rocksdb-advise-random-on-open** : Sets a hint of random access to the filesystem when a data file is opened.
* **rocksdb-allow-mmap-reads** : Allow the OS to mmap a data file for reads.
* **rocksdb-allow-mmap-writes** : Allow the OS to mmap a data file for writes.
* **rocksdb-allow-os-buffer** : Allow the OS to perform buffered reads.
* **rocksdb-background-sync** : Enables MyRocks to issue fsyncs for the WAL files every second. If WAL files are sync'ed on every commits, then enabling this option is redundant.
* **rocksdb-block-cache-size** : Size of the LRU block cache in RocksDB. This memory is reserved for the block cache, which is in addition to any filesystem caching that may occur.
* **rocksdb-block-restart-interval** : Number of keys for each set of delta encoded data.
* **rocksdb-block-size** : Size of the data block for reading sst files.
* **rocksdb-block-size-deviation
* **rocksdb-bulk-load** : When set, MyRocks will ignore checking keys for uniqueness or acquiring locks during transactions. This option should only be used when the application is certain there are no row conflicts, such as when setting up a new MyRocks instance from an existing MySQL dump.
* **rocksdb-bulk-load-size** : Sets the number of keys to accumulate before committing them to the storage engine during bulk loading.
* **rocksdb-bytes-per-sync** : Enables the OS to sync out file writes as data files are created.
* **rocksdb-cache-index-and-filter-blocks** : Requests RocksDB to use the block cache for caching the index and bloomfilter data blocks from each data file. If this is not yet, RocksDB will allocate additional memory to maintain these data blocks.
* **rocksdb-cf-options** : Enables setting options on the column families.
* **rocksdb-cfstats** : Enables the Information Schema ROCKSDB_CFSTATS for showing column family statistics.
* **rocksdb-checksums-pct** : Sets the percentage of rows to calculate and set MyRocks checksums.
* **rocksdb-collect-sst-properties** : Enables collecting statistics of each data file for improving optimizer behavior.
* **rocksdb-compact-cf** : Triggers a manual compaction within RocksDB of a specific column family.
* **rocksdb-compaction-sequential-deletes**
* **rocksdb-compaction-sequential-deletes-file-size**
* **rocksdb-compaction-sequential-deletes-window**
* **rocksdb-create-if-missing**
* **rocksdb-create-missing-column-families**
* **rocksdb-datadir**
* **rocksdb-db-write-buffer-size**
* **rocksdb-dbstats**
* **rocksdb-ddl**
* **rocksdb-debug-optimizer-n-rows**
* **rocksdb-debug-optimizer-no-zero-cardinality**
* **rocksdb-default-cf-options**
* **rocksdb-delete-obsolete-files-period-micros**
* **rocksdb-disableDataSync**
* **rocksdb-enable-thread-tracking**
* **rocksdb-error-if-exists**
* **rocksdb-force-flush-memtable-now**
* **rocksdb-global-info**
* **rocksdb-hash-index-allow-collision**
* **rocksdb-index-file-map**
* **rocksdb-index-type**
* **rocksdb-info-log-level**
* **rocksdb-is-fd-close-on-exec**
* **rocksdb-keep-log-file-num**
* **rocksdb-lock-wait-timeout**
* **rocksdb-log-file-time-to-roll**
* **rocksdb-manifest-preallocation-size**
* **rocksdb-max-background-compactions**
* **rocksdb-max-background-flushes**
* **rocksdb-max-log-file-size**
* **rocksdb-max-manifest-file-size**
* **rocksdb-max-open-files**
* **rocksdb-max-row-locks**
* **rocksdb-max-total-wal-size**
* **rocksdb-no-block-cache**
* **rocksdb-override-cf-options**
* **rocksdb-paranoid-checks**
* **rocksdb-pause-background-work**
* **rocksdb-perf-context**
* **rocksdb-perf-context-global**
* **rocksdb-perf-context-level**
* **rocksdb-rate-limiter-bytes-per-sec**
* **rocksdb-records-in-range**
* **rocksdb-seconds-between-stat-computes**
* **rocksdb-signal-drop-index-thread**
* **rocksdb-skip-fill-cache**
* **rocksdb-skip-log-error-on-recovery**
* **rocksdb-snapshot-dir**
* **rocksdb-stats-dump-period-sec**
* **rocksdb-store-checksums**
* **rocksdb-strict-collation-check**
* **rocksdb-strict-collation-exceptions**
* **rocksdb-table-cache-numshardbits**
* **rocksdb-use-adaptive-mutex**
* **rocksdb-use-fsync**
* **rocksdb-validate-tables**
* **rocksdb-verify-checksums**
* **rocksdb-wal-bytes-per-sync**
* **rocksdb-wal-dir**
* **rocksdb-wal-recovery-mode**
* **rocksdb-whole-key-filtering**
* **rocksdb-write-disable-wal**
* **rocksdb-write-ignore-missing-column-families**
* **rocksdb-write-sync**