This document shows how to use data-transport to read/write data from and to an mongodb database.


### Mongodb Reads ###

```
"""
In this case we are assuming a development database with no access control
"""
import transport
_args = {"db":"customers","context":"read","doc":"logs"}
reader = transport.factory.instance(**_args)
#
#reading logs into a data-frame
_df = reader.read()
_df.head()
```

Below we are reading from an aggregate command, will just return basic counts
```
pipeline = [{"$group":{"_id":null,"counts":{"$sum":1}}},{"$project":{"_id":0,"label":"row counts","counts":1}}]
cmd = {"aggregate":"customers","cursor":{},"allowDiskUse":True,"pipeline":pipeline}
count_df = reader.read(mongo=cmd)
print (count_df)
```

### Mongodb Writes ###
```
"""
In this case we are assuming a development database with no access control
"""
import transport
_args = {"db":"foo","context":"write"}
writer = transport.factory.instance(**_args)
```