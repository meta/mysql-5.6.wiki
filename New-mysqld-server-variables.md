# MySQL/InnoDB Server Variables

The following is a list of parameters which MySQL currently support that were added for Facebook's mysqld:

* **admin_port** : Sets the TCP/IP port to listen on for admin connections.  A value of 0, which is the default, means not to listen on a separate port.
* **admission_control_by_trx** : TBD
* **admission_control_filter** : A list of statement types that will be skipped during admission control checks.  The default is empty.  Can be a comma separated list containing any of the following: ALTER, BEGIN, COMMIT, CREATE, DELETE, DROP, INSERT, LOAD, SELECT, SET, REPLACE, ROLLBACK, TRUNCATE, UPDATE, SHOW, USE
* **allow_document_type** : Indicates whether the DOCUMENT type is allowed.  This is required for Docstore.  Default is false (i.e. Docstore is off by default).
* **allow_noncurrent_db_rw** : Controls whether the system will allow a query to access tables that are not in the current database.  Options are ON (default), LOG (log the query), LOG_WARN (LOG the query and send a warning to the client), and OFF (log the query and fail the statement).
* **binlog_file_basedir** : Path to set as base directory for binlog files.
* **binlog_index_basedir** : Path to set as base directory for binlog indexes.
* **block_create_memory** : If enabled, blocks the creation of non-temporary tables in the MEMORY storage engine outside of the 'mysql' database.  Default is false.
* **block_create_myisam** : If enabled, blocks the creation of non-temporary tables in the MyISAM storage engine outside of the 'mysql' database.  Default is false.
* **block_create_no_primary_key** : If enabled, blocks the create of any table without a primary key outside of the 'mysql' database.  Default is false.
* **disable_trigger** : If enabled, disables triggers for the session.  Default is false.
* **disable_working_set_size** : If enabled, disables maintaining the working set size.  Default is false.
* **enable_gtid_mode_on_new_slave_with_old_master** : If enabled, allows a slave to enable GTID mode even if the master does not support it.  This mode is designed for testing only.  Default is false.
* **expand_fast_index_creation** : Enables or disables improvements to the InnoDB fast index creation functionality.  Default is false.
* **filesort_max_file_size** : Sets the max size of a file to be used by filesort and raises an error if this is hit.
* **gap_lock_exceptions** : List of table name regex (e.g. 't1,t2,all_tables.*') for queries that require gaplock do not get logged to the `gap_lock_log_file` if `gap_lock_write_log` is enabled.
* **gap_lock_log_file** : Path to the log file for recording queries that use gaplocks.
* **gap_lock_raise_error** : Queries that run on InnoDB and require a gaplock return an error instead. Since MyRocks does not support gaplocks, this can help catch client applications that depend on gaplocks.
* **gap_lock_write_log** : Sets whether to log queries that require gaplocks to the `gap_lock_log_file`.
* **general_query_throttling_limit** : Enable throttling of general queries for highly stressed systems.  Valid values are 0-10000 and indicate the number of simultaneous queries.  0 indicates no throttling and is the default.
* **gtid_precommit** : If true, all auto generated GTIDs will be added into the gtid_executed set before flushing the binlog.  Default is false.
* **have_statement_timeout** : Specifies whether statements have timeout values.  Options are YES, NO, and DISABLED (default).
* **histogram_step_size_binlog_fsync** : Step size of the histogram used in tracking binlog fsyncs.
* **histogram_step_size_binlog_group_commit** : Step size of the histogram used in tracking number of threads in binlog group commit.
* **histogram_step_size_connection_create** : Step size of the histogram used in tracking the number of created connections.
* **histogram_step_size_ddl_command** : Step size of the histogram used in tracking the number of DDL commands.
* **histogram_step_size_delete_command** : Step size of the histogram used in tracking the number of delete commands.
* **histogram_step_size_handler_command** : Step size of the histogram used in tracking the number of handler commands.
* **histogram_step_size_insert_command** : Step size of the histogram used in tracking the number of insert commands.
* **histogram_step_size_other_command** : Step size of the histogram used in tracking the number of other commands.
* **histogram_step_size_select_command** : Step size of the histogram used in tracking the number of select commands.
* **histogram_step_size_transaction_command** : Step size of the histogram used in tracking the number of transaction commands.
* **histogram_step_size_update_command** : Step size of the histogram used in tracking the number of update commands.
* **hll_data_size_log2** : Specify the size of the hashtable.  This argument (which ranges from 1 to 32) causes the hashtable to use 2^<value> bytes of memory.  The default is 14.
* **innodb_aio_old_usecs** : AIO requests are scheduled in file offset order until they are this old (in microseconds).  Values can range from 100000 to 5000000 and the default is 500000.
* **innodb_aio_outstanding_requests** : The maximum number of outstanding AIO requests.  If this number is reached, new ones are stalled until space is available.  Values can range from 0 to 1024 and the default is 256.
* **innodb_aio_slow_usecs** : File read, write, and fsync requests that take this long (in microseconds) are marked as 'slow'.  Slow requests are also reported in SHOW STATUS, SHOW INNODB STATUS and table stats.  Values can range from 100000 to 5000000 and the default is 500000.
* **innodb_allow_ibuf_merges** : When enabled (default) this allows insert buffer merges.  This option is designed for testing and cannot be disabled on a release build.
* **innodb_buffer_pool_chunk_size** : Specifies the unit size for memory allocations (in bytes) for the buffer pool.  A value of 0 indicates not to use chunk allocation and to disable buffer pool resizing.  The default values is 1Mb.
* **innodb_buffer_pool_dump_pct** : Dumps the hottest N% percent of each buffer pool. Feature from 5.7.
* **innodb_buffer_pool_populate** : If enabled, preallocate (pre-fault) the page frames required for the mapping established by the buffer pool memory region.  Default is false.
* **innodb_buffer_pool_resizing_timeout** : Specifies a timeout for the buffer pool resizing operation (in seconds) that could be hit waiting for transactions.  Values range from 10 to 86400 (1 day) and the default is 10.
* **innodb_build_prev_version_sleep** : Sleep for this many seconds in row_vers_build_for_consistent_read().  This is a testing/debugging option and does not exist in the release build.  Values range from 0 to 6000 and the default is 0.
* **innodb_deadlock_detect** : Enables/disables deadlock detection checking.  Default is true (enabled).
* **innodb_defragment** : Enables/disables defragmentation.  Disabling it does not stop any currently running defragmentation operations, but does block new ones from starting.  Default is true (enabled).
* **innodb_defragment_fill_factor** : A real number from 0.7 to 1.0 (default 0.9) that indicates how full to leave each page during defragmentation.  This variable works along with **innodb_defragment_fill_factor_n_recs** and which ever of the two generates more defragmentation gain is applied.
* **innodb_defragment_fill_factor_n_recs** : An integer from 1 to 100 (default 20) that indicates how many records of space to leave free per page during defragmentation.  This variable works along with **innodb_defragment_fill_factor** and which ever of the two generates more defragmentation gain is applied.
* **innodb_defragment_frequency** : Specifies how often the defragmentation thread can request the X_LOCK on an index.  The value is an integer from 1 to 1000000 (default 100) and specifies the number of times per second.  The defragmentation thread checks to see if 1/N seconds have elapsed since it last worked on this index.
* **innodb_defragment_max_runtime_pct** : Specifies the maximum amount of the CPU (as percentage) that the defragment thread will use in order to avoid starving IO threads of CPU.  The value can range from 0 to 100 and the default is 50.
* **innodb_defragment_n_pages** : Specifies the number of pages to consider at the same time during a defragment operation.  The value can range from 2 to 32 and the default is 7.
* **innodb_defragment_pause** : Setting this to true will pause any running defragmentation operations and queue up any new ones.  Setting this to false will resume any running defragmentation operations.  Default is false.
* **innodb_defragment_stats_accuracy** : Specifies how many defragment statistics changes are allowed before the statistics are written to persistent storage.  A value of 0 (the default) disables defragment statistics tracking.
* **per_user_session_var_default_val** : Per user session variable default value.
* **protocol_mode** : Allows reducing the amount of metadata returned in the protocol.
* **range_optimizer_max_mem_size** : Controls the max memory for range optimizer. Feature from 5.7.
* **rbr_idempotent_tables** : List of tables to allow row-based replication to treat as idempotent.
* **select_into_file_fsync_size** : Triggers fsync when running `SELECT INTO OUTFILE` for this number of data bytes.
* **select_into_file_fsync_timeout** : Timeout/sleep in milliseconds after each fsync with `SELECT INTO OUTFILE`.
* **session_track_gtids** : Controls the amount of global transaction ids to be included in a response packet. Feature from 5.7.
* **use_db_uuid** : Set to use the database UUID for GTID instead of server_uuid to allow per database shard GTID generation.
* **write_query_throttling_limit** : Enable throttling of write queries for highly stressed systems.  Valid values are 0-5000 and indicate the number of simultaneous queries.  0 indicates no throttling and is the default.
