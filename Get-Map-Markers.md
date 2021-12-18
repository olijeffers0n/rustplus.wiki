# Getting the Map markers

Getting the map markers returns all of the map markers that you would see on the map while you were in-game:

The return of `socket.get_markers()` is a `List[RustMarker]`:
```py
class RustMarker:

	fields:
		id
        type
        x
        y
        steamId
        rotation
        radius
        colour1 : RustColour
        colour2 : RustColour
        alpha
        name
        sellOrders : List[RustSellOrder]

class RustColour:

	fields:
		x
		y
		z
		w

class RustSellOrder:

	fields:
		itemId
		quantity
		currencyId
		costPerItem
		itemIsBlueprint
		currencyIsBlueprint
}
```

```
Types:
	Player = 1
	Explosion = 2
	VendingMachine = 3
	CH47 = 4
	CargoShip = 5
	Crate = 6
```
