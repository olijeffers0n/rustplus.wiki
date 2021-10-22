# Getting Raw Map Data:

`getRawMapData()` returns an `RustMap` object:

```py
class RustMap:

	fields:
		width
		height
		jpgImage
		margin
		monuments : List[RustMonument]
		background

class RustMonument:

	fields:
		token
		x
		y
```

So, to access the monuments you must do something like this:
```py
map_data = await rust_socket.getRawMapData()

for monument in map_data.monuments:
    print(monument.token) 