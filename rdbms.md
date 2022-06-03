This document shows how to use data-transport to read/write data from and to a traditional RDBMS. The supported databases are PostgreSQL; SQLite; MySQL; Netezza ...

Read/Write functions respectively leverage pandas and sqlalchemy

### Bigquery

To handle a **dataset** and a **private_key** parameters must be supplied even if the execution of the query doesn't involve the dataset in question.

**Bigquery Read Functionality** :

```
import transport
reader = transport.factory.instance(provider='bigquery',context='read',dataset='covid19_italy',private_key='/home/me/my-service-key.json')
_df = reader.read(table='data_by_province',limit=1000)
print (_df.head())
#
# or 
_df = reader.read(sql='SELECT * FROM covid19_italy.data_by_province limit 100')
print (_df.head())
reader.close()
```

**Bigquery Write Functionality** :

Write functions can be done against a pandas data-frame or a list of objects that can be used  in lieu of pandas

```
import transport
import pandas as pd

pd = pd.DataFrame({"name":["steve","nico","elon"],"age":[40,30,5]})
writer = transport.factory.instance(provider='bigquery',dataset='out_dataset',private_key='/home/me/my-service-key.json')
writer.write(_df,table='friends')
writer.close()
```
### PostgreSQL
```
import transport
#
# reading the table of logs
reader = transport.factory.instance(provider="postgresql",database="mydb", table="logs","username"="steve","password="foo")
_df = reader.read(limit=10) #-- Will only read 10 rows, it is optional
```
If we are interested in limiting the records being read always provide a limit to the read


