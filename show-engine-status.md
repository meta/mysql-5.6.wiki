`*************************** 1. row ***************************`
  `Type: DBSTATS`
  `Name: rocksdb`
`Status: `
`** DB Stats **`
`Uptime(secs): 78.0 total, 38.0 interval`
`Cumulative writes: 1 writes, 0 keys, 1 commit groups, 0.5 writes per commit group, ingest: 0.00 GB, 0.00 MB/s`
`Cumulative WAL: 1 writes, 1 syncs, 0.50 writes per sync, written: 0.00 GB, 0.00 MB/s `
`Cumulative stall: 00:00:0.000 H:M:S, 0.0 percent`
`Interval writes: 0 writes, 0 keys, 0 commit groups, 0.0 writes per commit group, ingest: 0.00 MB, 0.00 MB/s`
`Interval WAL: 0 writes, 0 syncs, 0.00 writes per sync, written: 0.00 MB, 0.00 MB/s`
`Interval stall: 00:00:0.000 H:M:S, 0.0 percent`

`*************************** 2. row ***************************`
  `Type: CF_COMPACTION                                                                                                                                                                                    Name: __system__                                                                                                                                                                                     Status:                                                                                                                                                                                                ** Compaction Stats [__system__] **                                                                                                                                                                    Level    Files   Size(MB) Score Read(GB)  Rn(GB) Rnp1(GB) Write(GB) Wnew(GB) Moved(GB) W-Amp Rd(MB/s) Wr(MB/s) Comp(sec) Comp(cnt) Avg(sec) KeyIn KeyDrop`
`---------------------------------------------------------------------------------------------------------------------------------------------------------------------`
  `L0      1/0       0.00   0.2      0.0     0.0      0.0       0.0      0.0       0.0   0.0      0.0      0.0         0         0    0.000       0      0                                               Sum      1/0       0.00   0.0      0.0     0.0      0.0       0.0      0.0       0.0   0.0      0.0      0.0         0         0    0.000       0      0`
 `Int      0/0       0.00   0.0      0.0     0.0      0.0       0.0      0.0       0.0   0.0      0.0      0.0         0         0    0.000       0      0`
`Uptime(secs): 78.0 total, 78.0 interval                                                                                                                                                                AddFile(GB): cumulative 0.000, interval 0.000`
`Cumulative compaction: 0.00 GB write, 0.00 MB/s write, 0.00 GB read, 0.00 MB/s read, 0.0 seconds                                                                                                       Interval compaction: 0.00 GB write, 0.00 MB/s write, 0.00 GB read, 0.00 MB/s read, 0.0 seconds                                                                                                         Stalls(count): 0 level0_slowdown, 0 level0_slowdown_with_compaction, 0 level0_numfiles, 0 level0_numfiles_with_compaction, 0 stop for pending_compaction_bytes, 0 slowdown for pending_compaction_bytes, 0 memtable_compaction, 0 memtable_slowdown, interval 0 total count                                                                                                                                                                                                                                                                                                                                          *************************** 3. row ***************************                                                                                                                                           Type: CF_COMPACTION                                                                                                                                                                                    Name: default                                                                                                                                                                                        Status:                                                                                                                                                                                                ** Compaction Stats [default] **                                                                                                                                                                       Level    Files   Size(MB) Score Read(GB)  Rn(GB) Rnp1(GB) Write(GB) Wnew(GB) Moved(GB) W-Amp Rd(MB/s) Wr(MB/s) Comp(sec) Comp(cnt) Avg(sec) KeyIn KeyDrop                                              ---------------------------------------------------------------------------------------------------------------------------------------------------------------------                                   Sum      0/0       0.00   0.0      0.0     0.0      0.0       0.0      0.0       0.0   0.0      0.0      0.0         0         0    0.000       0      0                                               Int      0/0       0.00   0.0      0.0     0.0      0.0       0.0      0.0       0.0   0.0      0.0      0.0         0         0    0.000       0      0                                              Uptime(secs): 78.0 total, 78.0 interval `
`AddFile(GB): cumulative 0.000, interval 0.000`
`Cumulative compaction: 0.00 GB write, 0.00 MB/s write, 0.00 GB read, 0.00 MB/s read, 0.0 seconds`
`Interval compaction: 0.00 GB write, 0.00 MB/s write, 0.00 GB read, 0.00 MB/s read, 0.0 seconds`
`Stalls(count): 0 level0_slowdown, 0 level0_slowdown_with_compaction, 0 level0_numfiles, 0 level0_numfiles_with_compaction, 0 stop for pending_compaction_bytes, 0 slowdown for pending_compaction_bytes, 0 memtable_compaction, 0 memtable_slowdown, interval 0 total count`

`*************************** 4. row ***************************`
  `Type: Memory_Stats`
  `Name: rocksdb`
`Status: `
`MemTable Total: 384`
`MemTable Unflushed: 384`
`Table Readers Total: 0`
`Cache Total: 295`
`Default Cache Capacity: 0`
