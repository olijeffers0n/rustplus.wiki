# Getting the Map markers

Getting the map markers returns all of the map markers that you would see on the map while you were in-game:

```
Player = 1
Explosion = 2
VendingMachine = 3
CH47 = 4
CargoShip = 5
Crate = 6
```
The return of `socket.getMarkers()` is an `AppMapMarkers` which contains repeated `AppMarker`:
```
message AppMarker {

	required uint32 id = 1
	required AppMarkerType type = 2
	required float x = 3
	required float y = 4
	optional uint64 steamId = 5
	optional float rotation = 6
	optional float radius = 7
	optional Vector4 color1 = 8
	optional Vector4 color2 = 9
	optional float alpha = 10
	optional string name = 11
	repeated AppMarker.SellOrder sellOrders = 13

	message SellOrder {
		required int32 itemId = 1
		required int32 quantity = 2
		required int32 currencyId = 3
		required int32 costPerItem = 4
		required int32 amountInStock = 5
		required bool itemIsBlueprint = 6
		required bool currencyIsBlueprint = 7
	}

}
```
