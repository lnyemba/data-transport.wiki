This document shows how to use the **data-transport** to read/write aginst mongodb

### Mongodb Reads ###

```
"""
In this case we are assuming a development database with no access control
"""
import transport
_args = {"db":"foo","context":"read"}
reader = transport.factory.instance(**_args)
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