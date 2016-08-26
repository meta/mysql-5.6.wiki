Helpful things to keep in mind when using the MyRocks storage engine.

# Reverse Column Families (for descending scans)
For workloads where descending scans are needed often, e.g. `ORDER BY DESC LIMIT 100`, utilizing reverse column families will increase performance.  To understand why, we need to take a look at how keys are stored within RocksDB.

RocksDB keys are memcomparable with each other, see a general description of the format here: https://github.com/facebook/mysql-5.6/wiki/MyRocks-record-format#memcomparable-format

There are two types of memcmp which we do in RocksDB storage engine: regular and reverse. By default, we use a direct comparator which is effectively the same as `memcmp`. However, if the column family name starts with "rev:", we internally use a "reverse" comparator `(return -memcmp(a,b));` 

This reverse comparison makes it more efficient to iterate ranges in reverse. One reason is because RocksDB uses prefix compression inside blocks of SST files. (see more information here: https://github.com/facebook/mysql-5.6/wiki/MyRocks-advantages-over-InnoDB#prefix-key-encoding). This somewhat slows a typical reverse iterator. By reversing the ordering of keys, we make reverse iteration faster (for instance, on queries such as `select * from t1 desc limit 100;`)

It is important to note that due to the nature of column families either using a regular or "reverse" comparator, either `ORDER BY ASC` or `ORDER BY DESC` will be slower for each column family.

An example usage of a reverse column family.  Here `foo` is a reverse column family, while `bar` is a regular column family.
```
create table t1 (
  pk int primary key,
  a int not null,
  b int not null,
  key(a) comment 'rev:foo',
  key(b) comment 'bar'
) engine=rocksdb;

# fill table here...

select a from t1 order by a limit 5;
```