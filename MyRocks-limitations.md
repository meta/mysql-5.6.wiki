Currently MyRocks lacks lots of features compared to InnoDB.

* [Online DDL](https://github.com/facebook/mysql-5.6/issues/47) is not supported yet
* [EXCHANGE PARTITION does not work in MyRocks yet](https://github.com/facebook/mysql-5.6/issues/264)
* Lack of [SAVEPOINT support](https://github.com/facebook/mysql-5.6/issues/52)
* Transportable Tablespace, Foreign Key, Spatial Index, and Fulltext Index are not supported
* ROW based binary logging must be used. Statement based binary logging may cause data inconsistency between master and slave because MyRocks does not support Next-Key Locking.
* [SELECT .. LOCK IN SHARE MODE is not supported yet](https://github.com/facebook/mysql-5.6/issues/336)
* "*_bin" collation has to be used on CHAR/VARCHAR indexed columns. By default, not using *_bin collation is not allowed. You can optionally use it by setting rocksdb_strict_collation_exceptions='t1' (table names with regex format), but covering index doesn’t work in that case.
* Full durability with XA (binlog and MyRocks) is not supported (can be supported but is very slow). We need semisync with fast failover for data consistency after crash recovery
* Either ORDER BY DESC or ASC is slow. This is because of "Prefix Key Encoding" feature in RocksDB. See http://www.slideshare.net/matsunobu/myrocks-deep-dive/58 for details. By default, ascending scan is faster but descending scan is slower. By configuring "reverse column family”, descending scan is faster but ascending scan is slower. Note that InnoDB also [imposes a cost](http://mysqlserverteam.com/mysql-8-0-labs-descending-indexes-in-mysql/) when the index is scanned in the opposite order.

