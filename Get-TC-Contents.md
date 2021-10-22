# Getting the TC contents

This is an implementation of the `getEntityInfo` but it makes it more human-readable

```py
socket.getTCStorageContents(EID : int, combineStacks : bool)
```

Returns a `RustContents` object:
```py
class RustContents:

    fields:
        protectionTime
        hasProtection
        contents : List[RustItem]

```

The `RustItem` is the following:
```py
class RustItem:

    fields:
        name
        itemId
        quantity
        isBlueprint
```