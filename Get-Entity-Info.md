# Getting Entity Info

Calling `getEntityInfo` returns an `AppEntityInfo` object with a lot of data on the Entity.

```py
info = socket.getEntityInfo(EntityID)

# Getting the Entity Type
print(info.type)
```
```
Switch = 1
Alarm = 2
StorageMonitor = 3
```
```py
# Getting the payload
print(info.payload)
```
```
optional bool value
repeated Item items
optional int32 capacity
optional bool hasProtection
optional uint32 protectionExpiry

message Item {
    required int32 itemId
    required int32 quantity
    required bool itemIsBlueprint
}
```
