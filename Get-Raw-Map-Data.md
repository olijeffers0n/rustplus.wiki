# Getting Raw Map Data:

`get_raw_map_data()` returns an `RustMap` object:

```py
class RustMap:

	fields:
		width
		height
		jpg_image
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
map_data = await rust_socket.get_raw_map_data()

for monument in map_data.monuments:
    print(monument.token) 
```