# Transaction Isolation in MyRocks

## Overview
MyRocks supports two of the four transaction isolation levels: _Read committed_ and _Repeatable reads_ (see https://en.wikipedia.org/wiki/Isolation_(database_systems)#Isolation_levels).

These transaction isolation modes use snapshots.  A snapshot is a RocksDB object that provides the ability to see a consistent view of the database from a specific point in time.  For SELECT queries, the data that will be visible is always the data that existed at the time the snapshot was created.  For INSERT and UPDATES an error will be generated if an attempt is made to change a row that has been changed by another connection since the snapshot was created.

In _Repeatable read_ mode, a snapshot is held for the duration of the **transaction**, so all statements in the transaction see the same view of the database.  In _Read committed_ mode, a snapshot is held for the duration of a **statement**, so each statement can see any changes that occurred before the statement started and none of the changes since then.

## Differences between MyRocks and other database systems
Due to the way MyRocks implements these transaction isolation levels, there will be various differences between MyRocks and other database systems.

1. MyRocks attempts to delay the point at which it takes a snapshot as long as possible.  The affects of this will show up in _Repeatable read_ mode.  In some database systems the transaction can only see changes that occurred before the transaction started.  In MyRocks we delay the start of the snapshot until the first data is read, which occurs sometime after the transaction starts.  That means that the following scenario may get different results.

    ````
    <client 1>                                  |   <client 2>
    CREATE TABLE t1(pk INT PRIMARY KEY);        |
    INSERT INTO t1 VALUES(1);                   |
    SET SESSION TRANSACTION ISOLATION LEVEL     |
        REPEATABLE READ;                        |
                                                |   SET SESSION TRANSACTION ISOLATION LEVEL
                                                |       REPEATABLE READ;
    BEGIN                                       |
                                                |   INSERT INTO t1 VALUES(2);
    SELECT COUNT(*) FROM t1                     |
    ```

    On MyRocks the result will be 2 while on other systems it may be 1.

2. In _Read committed_ mode MyRocks may have different behavior on long running statements.  If you have a table with a million rows in it and execute a statement that updates every row in one connection while in another connection one of those rows also gets updated, MyRocks will generate an error when the long running statement reaches the updated row.  Other databases systems may execute successfully as they may not detect the difference in the changed row since the start of the statement - they may only detect changes in a row if they occurred between reading the row and changing the row later.