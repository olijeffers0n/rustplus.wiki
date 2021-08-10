# Getting the map

Calling `socket.getMap()` returns a PIL image of the map, but you can customise what you want the map formatted to:

```py
socket.getMap(AddMonumentIcons : bool, AddEvents : bool, AddVendingMachines: bool)
```

You can then call `.show()` or `.save("name.png")` to show or save it respectively