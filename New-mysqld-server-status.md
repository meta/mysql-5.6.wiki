New server status codes returned by mysqld in the Facebook branch by the new MyRocks storage engine:

* `HA_ERR_ROCKSDB_UNIQUE_NOT_SUPPORTED =  (HA_ERR_LAST+1)` -- returned when unique indexes are not supported

* `HA_ERR_ROCKSDB_PK_REQUIRED          =  (HA_ERR_LAST+2)`

* `HA_ERR_ROCKSDB_TOO_MANY_LOCKS       =  (HA_ERR_LAST+3)`