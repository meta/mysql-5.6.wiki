MyRocks supports crash recovery. Crash recovery is done by replaying transaction logs from WAL (Write Ahead Log) files. MyRocks has a system variable rocksdb_wal_recovery_mode to control how to apply logs, if any of the WAL entry is corrupted.

* 0 If detecting corrupted WAL entry, if the entry is the last one, truncating the entry and start instance. Otherwise, refuse to start.

* 1 Failing to start if detecting any corrupted WAL entry. This is the most conservative recovery mode.

* 2 (Default in MyRocks): If detecting corrupted WAL entry in the middle of the WAL, truncating all of WAL entries after that (even though there are uncorrupted entries) and start the instance. This is a desired behavior in MySQL, since the instance state is consistent. It can recover lost data from instances in the same replica set.

* 3 If detecting corrupted WAL entry in the middle of the WAL, skip the WAL and continue to apply as many healthy WAL entries as possible. This is the most dangerous recovery option and it is not generally recommended.