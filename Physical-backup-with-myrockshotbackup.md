Facebook's MySQL 5.6 includes MyRocks hot backup (online physical backup) tool "myrockshotbackup". With myrockshotbackup, you can easily take a physical copy from a running MyRocks instance to local or remote server, without stopping the source instance.

## Usage
Here is an example usage.
```
[src_host]$ myrockshotbackup --user=root --password=pw --port=3306 --stream=tar --checkpoint_dir=/data/mysql/backup | ssh -o NoneEnabled=yes dst_host 'tar -xi -C /data/mysql/backup_from_src'

[dst_host]$ myrockshotbackup --move_back --datadir=/data/mysql/3306 --rocksdb_datadir=/data/mysql/3306/.rocksdb --rocksdb_waldir=/data/mysql/3306 --backup_dir=/data/mysql/backup_from_src
```

## How it works
* myrockshotbackup is a tiny script (~500 lines), written in Python. It's located at scripts/myrockshotbackup.
* myrockshotbackup supports streaming backup, which is similar to xtrabackup. With streaming backup, you can easily send backups to remote servers via other transfer protocols such as SSH.
* myrockshotbackup instructs MyRocks to create a checkpoint -- consistent snapshot via hard links. Hard links are stored at --checkpoint_dir. Then myrockshotbackup starts sending files under --checkpoint_dir. MyRocks must have write access under --checkpoint_dir.
* myrockshotbackup renews checkpoint every --interval seconds. We call it "Rolling Checkpoints". When renewing a checkpoint, myrockshotbackup discards old checkpoint then sending files from new checkpoint. myrockshotbackup remembers files sent and skips sending same file multiple files. Rolling Checkpoints has the following advantages.

1. Total checkpoint size is limited. If creating a checkpoint at starting backup then keeping it until backup ends, checkpoint size might become huge because old SST files remain after multiple compaction.
2. Starting MyRocks destination instance doesn't take much time. After taking backups, on destination instance, applying WAL files and catching up replication is needed. With Rolling Checkpoints, replication starts from the last round of the checkpoint, which is short enough period, independent from backup size. Without Rolling Checkpoint, you need to start replication from starting time of the backup, which may take very long time to catch up.

* myrockshotbackup sends MySQL meta files (*.frm) too. myrockshotbackup does not support InnoDB files.
* --move-back is needed to place SST (*.sst), WAL (*.log), *.frm files properly. With streaming backup, all files are sent to single destination directory (--backup_dir), so moving back (--move-back) is needed to move them. xtrabackup streaming has the same requirement.