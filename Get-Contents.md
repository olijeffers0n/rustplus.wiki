# Getting the contents of a storage monitor

This is an implementation of the `get_entity_info` but it makes it more human-readable

```py
socket.get_storage_contents(eid : int, combine_stacks : bool)
```

Returns a `RustContents` object:
```py
class RustContents:

    fields:
        protection_time
        has_protection
        contents : List[RustItem]

```

The `RustItem` is the following:
```py
class RustItem:

    fields:
        name
        item_id
        quantity
        is_blueprint