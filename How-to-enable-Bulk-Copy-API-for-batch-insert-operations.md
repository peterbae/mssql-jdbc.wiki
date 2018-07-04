The "Bulk Copy for Batch Insert" API is available starting from JDBC Driver version [6.5.4-preview](https://github.com/Microsoft/mssql-jdbc/releases/tag/v6.5.4). This feature allows users to emulate a bulk copy operation when performing a batch insert against an Azure Data Warehouse, significantly improving performance. The goal of this API is to parse a user's batch insert query, leverage the parsed parameters against the existing Bulk Copy API, and perform an accurate insert.

This page describes various ways to enable the Bulk Copy for Batch Insert API, as well as some of its limitations.

This feature is only applicable to **PreparedStatement's** and **CallableStatement's** `executeBatch` & `executeLargeBatch` APIs.

## Prerequisites
There are two prerequisites to enable Bulk Copy for Batch Insert.

1. The server must be an Azure Data Warehouse.
2. The query must be an insert query (the query may contain comments, but the query must start with the INSERT keyword for this feature to come into effect).

## Enabling Bulk Copy for Batch Insert

There are three ways to enable Bulk Copy for Batch Insert.

### 1. Enabling with a connection property:

Adding **useBulkCopyForBatchInsert=true;** to the connection string enables this feature.

```
connection = DriverManager.getConnection("jdbc:sqlserver://localhost;userName=user;password=password;database=test;useBulkCopyForBatchInsert=true;");
```

### 2. Enabling with `setUseBulkCopyForBatchInsert()` method from SQLServerConnection:

Calling **SQLServerConnection.setUseBulkCopyForBatchInsert(true)** enables this feature.

**SQLServerConnection.getUseBulkCopyForBatchInsert()** retrieves the current value for **useBulkCopyForBatchInsert** connection property.

Note that the value for **useBulkCopyForBatchInsert** stays constant for each PreparedStatement at the time of its initialization, and subsequent calls to **SQLServerConnection.setUseBulkCopyForBatchInsert()** will not affect the value of **useBulkCopyForBatchInsert** for any existing PreparedStatements.

### 3. Enabling with `setUseBulkCopyForBatchInsert()` method from SQLServerDataSource object:

Similar to above, but using SQLServerDataSource to create a SQLServerConnection object. Both methods achieve the same result.

## Limitations

The following limitations currently apply to this feature:

1. Insert queries that contain INSERT-SELECT expressions (e.g. INSERT INTO TABLE **SELECT * FROM TABLE2**) are not supported.
2. Insert queries that contain multiple VALUE expressions (e.g. INSERT INTO TABLE VALUES **(1, 2) (3, 4)**) are not supported.
3. Insert queries that are followed by the OPTION clause or joined with other queries that are not part of the INSERT query are not supported.

If the query fails due to non-SQL server related errors, the driver will log the error message and fallback to the original logic for batch insert.