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
        steam_id
        rotation
        radius
        colour1 : RustColour
        colour2 : RustColour
        alpha
        name
        sell_orders : List[RustSellOrder]

class RustColour:

	fields:
		x
		y
		z
		w

class RustSellOrder:

	fields:
		ite_id
		quantity
		currency_id
		cost_per_item
		item_is_blueprint
		currency_is_blueprint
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
