# Getting Entity Info

Calling `get_entity_info` returns an `RustEntityInfo` object with a lot of data on the Entity.

```py
info = await socket.get_entity_info(EntityID)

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
        has_protection
        protection_expiry

class RustEntityInfoItem:

    fields:
        item_id
        quantity
        item_is_blueprint

