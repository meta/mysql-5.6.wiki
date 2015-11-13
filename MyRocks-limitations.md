Currently MyRocks lacks lots of features compared to InnoDB.

* No support for Partitions, Online DDL, Transportable Tablespace, Foreign Key, Spatial Index, and Fulltext Index
* All tables must have PRIMARY KEY
* ROW based binary logging must be used. Statement based binary logging may cause data inconsistency between master and slave because MyRocks does not support Next-Key Locking.
* SELECT .. LOCK IN SHARE MODE is not supported.
* "*_bin" collation has to be used on CHAR/VARCHAR indexed columns. By default, not using *_bin collation is not allowed. You can optionally use it, but covering index doesn’t work in that case.
* Full durability with XA (binlog and MyRocks) is not supported (can be supported but is very slow). We need semisync with fast failover for data consistency after crash recovery
* Either ORDER BY DESC or ASC is slow (can be configured per index, with “reverse column family” feature)
* Lack of SAVEPOINT support
