This document shows how to use data-transport to read/write data from and to a traditional RDBMS. PostgreSQL; SQLite; MySQL; Netezza

### Bigquery

To handle a **dataset** and a **private_key** parameters must be supplied even if the execution of the query doesn't involve the dataset in question.

```
import transport
reader = transport.factory.instance(provider='bigquery',context='read',dataset='covid19_italy',private_key='/home/me/my-service-key.json')
_df = reader.read(table='data_by_province',limit=1000)
print (_df.head())
#
# or 
_df = reader.read(sql='SELECT * FROM covid19_italy.data_by_province limit 100')
print (_df.head())
```
### PostgreSQL
```
import transport
#
# reading the table of logs
reader = transport.factory.instance(provider="postgresql",database="mydb", table="logs","username"="steve")
_df = reader.read(limit=10) #-- Will only read 10 rows, it is optional
```
If we are interested in limiting the records being read
