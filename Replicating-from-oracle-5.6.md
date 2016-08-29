fb-mysql is compatible when replicating from Oracle's 5.6 even with all the new features such a Global Transaction Identifiers (GTID). Replicating from fb-mysql to Oracle's 5.6 is compatible with statement based replication (SBR). but this is not the case with row based replication (RBR) due to the following features in fb-mysql:

* Table map log event's format is changed to include column names. This ensures RBR works with different schema on master and slave.
* Primary key and sign information is included in table map log event.

