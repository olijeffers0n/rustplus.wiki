# Getting the TC contents

This is an implementation of the `getEntityInfo` but it makes it more human-readable

```py
socket.getTCStorageContents(EID : int, combineStacks : bool)
```

Returns a dictionary of data:
```py
{
    "protectionTime" : TimeDelta,
    "hasProtection" : bool,
    "contents" : list[Storage_Item]
}
```

The `Storage_Item` has the following fields:
```py
- name : str
- itemId : int
- quantity : int
- isBlueprint : bool
```