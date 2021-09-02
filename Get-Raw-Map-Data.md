# Getting Raw Map Data:

`getRawMapData()` returns an `AppMap` object:

```
message AppMap {

	required uint32 width
	required uint32 height
	required bytes jpgImage
	required int32 oceanMargin
	repeated AppMap.Monument monuments
	optional string background

	message Monument {
		required string token
		required float x
		required float y
	}

}
```

So, to access the monuments you must do something like this:
```py
map_data = rust_socket.getRawMapData()

for monument in map_data.monuments:
    print(monument.token) 