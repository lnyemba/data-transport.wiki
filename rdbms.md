This document shows how to use data-transport to read/write data from and to a traditional RDBMS. PostgreSQL; SQLite; MySQL; Netezza

```
import transport
#
# reading the table of logs
reader = transport.factory.instance(provider="postgresql",database="mydb", table="logs","username"="steve")
_df = reader.read(limit=10) #-- Will only read 10 rows, it is optional
```
If we are interested in limiting the records being read
