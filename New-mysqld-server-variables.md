# MySQL/InnoDB Server Variables

The following is a list of parameters which MySQL currently support that were added for Facebook's mysqld:

* **gap_lock_exceptions** : List of table name regex (e.g. 't1,t2,all_tables.*') for queries that require gaplock do not get logged to the `gap_lock_log_file` if `gap_lock_write_log` is enabled.
* **gap_lock_log_file** : Path to the log file for recording queries that use gaplocks.
* **gap_lock_raise_error** : Queries that run on InnoDB and require a gaplock return an error instead. Since MyRocks does not support gaplocks, this can help catch client applications that depend on gaplocks.
* **gap_lock_write_log** : Sets whether to log queries that require gaplocks to the `gap_lock_log_file`.
