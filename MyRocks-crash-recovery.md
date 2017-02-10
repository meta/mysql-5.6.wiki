MyRocks supports crash recovery. Crash recovery is done by replaying transaction logs from WAL (Write Ahead Log) files. MyRocks has a system variable rocksdb_wal_recovery_mode to control how to apply logs, if any of the WAL entry is corrupted.

* 0 If detecting corrupted WAL entry, if the entry is the last one, truncating the entry and start instance. Otherwise, refuse to start.

* 1 (Default in MyRocks): Failing to start if detecting any corrupted WAL entry. This is the most conservative recovery mode.

* 2 : If detecting corrupted WAL entry in the middle of the WAL, truncating all of WAL entries after that (even though there are uncorrupted entries) and start the instance. For Replication Slave, this option is fine, since the crashed slave instance can recover lost data from instances from master without breaking consistency. For Replication Master, this option may end up losing data if you do not run failover. For example, if master mysqld crashed and restarted (by mysqld_safe, or auto restart after OS reboot) and silently truncated several WAL entries, the master lose some data while other slaves have them.

* 3 : If detecting corrupted WAL entry in the middle of the WAL, skip the WAL and continue to apply as many healthy WAL entries as possible. This is the most dangerous recovery option and it is not generally recommended.