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
* **innodb_dump_core_without_large_mem_buf** : Drop the buffer pool when performing a coredump to reduce the size of the corefile.
* **innodb_enable_slave_update_table_stats** : Records table stats performed by slave threads.
* **innodb_evicted_pages_sampling_ratio** : Records the age of the evicted page according to this sampling ratio.
* **innodb_force_index_records_in_range** : When force index is used, overrides the number of records returned by records_in_range() with this value.
* **innodb_fsync_freq** : Invoke fsync each time this number of bytes have been written to a file when a new file is being created.
* **innodb_histogram_step_size_async_read** : Size of histogram bins for tracking async reads.
* **innodb_histogram_step_size_async_write** : Size of the histogram bins for tracking async writes.
* **innodb_histogram_step_size_double_write** : Size of the histogram bins for tracking double writes.
* **innodb_histogram_step_size_file_flush_time** : Size of the histogram bins for tracking file flush latency.
* **innodb_histogram_step_size_fsync** : Size of the histogram bins for tracking fsync latency.
* **innodb_histogram_step_size_log_write** : Size of the histogram bins for tracking transaction log writes.
* **innodb_histogram_step_size_sync_read** : Size of the histogram bins for tracking synchronous reads.
* **innodb_histogram_step_size_sync_write** : Size of the histogram bins for tracking synchronous writes.
* **innodb_idle_flush_pct** : Percent of buffer pool which should be flushed when InnoDB has the resources for it.
* **innodb_load_table_thread** : Number of threads to load tables during crash recovery.
* **innodb_lra_debug** : Debug only test variable.
* **innodb_lra_n_spaces** : Number of tablespaces a client can access before logical read ahead is disabled for them. Otherwise, logical read ahead starts when a client access a table.
* **innodb_lra_pages_before_sleep** : Defines the number of node pointer records traversed before sleeping this thread for a short time to allow other threads to access the index lock.
* **innodb_lra_size** : Size in MB of data to prefetch by the logical read ahead.
* **innodb_lra_sleep** : Time to sleep before processing the next batch of lra pages.
* **innodb_lru_manager_max_sleep_time** : Maximum time limit in milliseconds for a single LRU tail flush iteration.
* **innodb_monitor_gaplock_query** :  Write queries that use gap lock for debugging to log file.
* **innodb_monitor_gaplock_query_filename** :  File to write out the SQL queries that use gap lock.
* **innodb_monitor_gaplock_query_print_verbose** :  Print gap lock information along with query.
* **innodb_page_cleaner_adaptive_sleep** : Enable adaptive sleep time calculation for page cleaner thread.
* **innodb_prefix_index_cluster_optimization** : Enable prefix optimization to sometimes avoid cluster index lookups.
* **innodb_recv_ibuf_operations** : Enables ibuf record merging during crash recovery.
* **innodb_segment_reserve_factor** : If the number of unused, but reserved pages in a segment is below this value * reserved pages, then allocate a new empty extent to the segment.
* **innodb_simulate_comp_failures** : Debug testing only, simulate compression failures.
* **innodb_stats_recalc_threshold** : Percentage of rows changed in a table to trigger persistent statistics recalculation.
* **innodb_sync_checkpoint_limit** : Percentage used to override the sync and async checkpoint limits and increase the % of dirty buffers in the buffer pool.
* **innodb_sync_pool_size** : The size of the shared sync pool buffer InnoDB uses to store system lock and condition variables.
* **innodb_trx_log_write_block_size** : Transaction log write block size. Configure this to be the size of the OS file system block size will reduce the extra read during log writes. Set to 0 to disable this feature.
* **innodb_txlog_init_rate** : Determine how fast (bytes/sec) InnoDB initializes a new transaction log.
* **innodb_use_fdatasync** : Use fdatasync instead of fsync if supported.
* **innodb_zlib_strategy** : Debug/Test only to determine zlib strategy.
* **innodb_zlib_wrap** : Tells zlib not to compute adler32 values. Changing dynamically may cause crash recovery failures.
* **legacy_user_name_pattern** : Regex pattern string of a legacy user name.
* **log_column_names** : Writes column name information in table map log events.
* **log_datagram** : Enable logging queries to a unix local datagram socket. Alternative to slow query log.
* **log_datagram_usecs** : Log queries longer than log-datagram-usecs to a unix local datagram socket.
* **log_global_var_changes** : Log all global variable changes to the error log.
* **log_gtid_unsafe_statements** : Log all unsafe gtid statements to the error log.
* **log_legacy_user** : Log legacy user names in slow query log.
* **log_only_query_comments** : Writes only the comments part at the beginning of the query in Rows_query_log_events.
* **log_throttle_legacy_user** : Log at most this many 'LEGACY_USER' entries per minute to the slow query log.
* **max_nonsuper_connections** : The maximum number of total active connections for non-super user (0 = no limit).
* **max_running_queries** : The maximum number of running queries allowed for a database (0 = no limit).
* **max_statement_time** : Maximum execution time for a statement.
* **max_waiting_queries** : Maximum number of waiting queries allowed for a database (0 = no limit).
* **mts_dynamic_rebalance** : Shuffle DB's within workers periodically for load balancing.
* **mts_imbalance_threshold** : Percent of load on a worker to trigger worker thread rebalancing.
* **net_compression_level** : Compression level for compressed master/slave protocol (when enabled) and client connections (when requested).
* **num_conn_handling_threads** : Use these many threads to offload accept threads. 
* **num_sharded_listen_sockets** : Use more than 1 socket to listen on the same mysqld port.
* **num_sharded_locks** : How many shards to use to reduce lock-contention.
* **part_scan_max** : The optimizer will scan up to this many partitions for data to estimate rows before resorting to a rough approximation based on the data gathered up to that point.
* **peak_lag_sample_rate** : The rate of sampling replayed events on slave to determine the peak replication lag over some period. 
* **peak_lag_time** : The time frame peak lag is measured within, in seconds. 
* **per_user_session_var_default_val** : Per user session variable default value.
* **per_user_session_var_user_name_delimiter** : Per user session variable user name delimiter. 
* **process_can_disable_bin_log** : Allow PROCESS to disable bin log, not just SUPER.
* **protocol_mode** : Allows reducing the amount of metadata returned in the protocol.
* **range_optimizer_max_mem_size** : Controls the max memory for range optimizer. Feature from 5.7.
* **rbr_idempotent_tables** : List of tables to allow row-based replication to treat as idempotent.
* **read_only_error_msg_extra** : Set this variable to print out extra error information, which will be appended to read_only error messages. 
* **read_only_slave** : Blocks disabling read_only if the server is a slave.
* **reset_seconds_behind_master** : When TRUE reset Seconds_Behind_Master to 0 when SQL thread catches up to the IO thread. This is the original behavior but also causes reported lag to flip-flop between 0 and the real lag when the IO thread is the bottleneck.
* **rpl_event_buffer_size** : The size of the preallocated event buffer for slave connections that avoids calls to malloc & free for events smaller than this.  
* **rpl_read_size** : The size for reads done from the binlog and relay log.
* **rpl_receive_buffer_size** : The size of input buffer for the socket used during receving events from a master.
* **rpl_semi_sync_master_histogram_trx_wait_step_size** : Histogram step size for transaction wait time.
* **rpl_send_buffer_size** : The size of output buffer for the socket used during sending events to a slave.
* **rpl_skip_tx_api** : Use write batches for replication thread instead of tx api. 
* **select_into_file_fsync_size** : Triggers fsync when running `SELECT INTO OUTFILE` for this number of data bytes.
* **select_into_file_fsync_timeout** : Timeout/sleep in milliseconds after each fsync with `SELECT INTO OUTFILE`.
* **send_error_before_closing_timed_out_connection** : Send error before closing connections due to timeout.
* **separate_conn_handling_thread** : Use a separate thread from the accept thread to offload connection handling.  
* **session_track_gtids** : Controls the amount of global transaction ids to be included in a response packet. Feature from 5.7.
* **slave_gtid_info** : Whether SQL threads update mysql.slave_gtid_info table.
* **slave_run_triggers_for_rbr** : Modes for how triggers in row-base replication on slave side will be executed. Legal values are NO (default), YES and LOGGING. 
* **slave_use_idempotent_for_recovery** : Modes for how replication events should be executed during recovery for ROW based binlog format.
* **slow_log_if_rows_examined_exceed** : Log queries that examine more than slow_log_if_rows_examined_exceed rows to file.
* **socket_umask** : Socket umask for the unix socket established by mysqld. 
* **sql_log_bin_triggers** : Record row changes generated by execution of triggers in binlog.
* **ssl** : Enable SSL for connection.  
* **super_read_only** : Enable read_only, and also block writes by users with the SUPER privilege.
* **tmp_table_max_file_size** : The max size of a file to use for a temporary table and raise an error when exceeded.
* **tmp_table_rpl_max_file_size** : The max size of a file to use for a temporary table created by a replication thread and raise an error when exceeded.
* **unique_check_lag_reset_threshold** : Stop enabling skip_unique_check when lag drops below this threshold.
* **unique_check_lag_threshold** : Automatically enable skip_unique_check when lag exceeds this threshold.
* **use_db_uuid** : Set to use the database UUID for GTID instead of server_uuid to allow per database shard GTID generation.
* **use_fbson_input_format** : Uses FBSON format as document type input. This session value is set to true for SQL threads when inserting document fields received through row based replication. 
* **use_fbson_output_format** : Uses FBSON format as document type output.
* **use_lock_sharding** : Use sharding to reduce contention on certain high-contention locks.  
* **use_socket_sharding** : Use multiple listen sockets on the same mysqld port.
* **working_duration** : The period of time for which we want working set size statistics.
* **write_query_throttling_limit** : Enable throttling of write queries for highly stressed systems.  Valid values are 0-5000 and indicate the number of simultaneous queries.  0 indicates no throttling and is the default.