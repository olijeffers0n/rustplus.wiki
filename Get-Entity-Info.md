# Getting Entity Info

Calling `getEntityInfo` returns an `RustEntityInfo` object with a lot of data on the Entity.

```py
info = await socket.getEntityInfo(EntityID)

# Getting the Entity Type
print(info.type)
```
```
Switch = 1
Alarm = 2
StorageMonitor = 3
```
This is the format of the RustEntityInfo:
```py
class RustEntityInfo:

    fields: 
        type
        value
        items : RustEntityInfoItem
        capacity
        hasProtection
        protectionExpiry

class RustEntityInfoItem:

    fields:
        itemId
        quantity
        itemIsBlueprint


