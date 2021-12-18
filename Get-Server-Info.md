# Getting server info

Calling `socket.get_info()` returns a `RustInfo` object:

```py
class RustInfo:

	fields:
		url
		name
		map
		size
		players
		max_players
		queued_players
		seed
```