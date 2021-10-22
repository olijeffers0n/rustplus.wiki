# Getting the map

Calling `socket.getMap()` returns a PIL image of the map, but you can customise what you want the map formatted to:

```py
socket.getMap(AddMonumentIcons : bool, AddEvents : bool, AddVendingMachines: bool, overrideImages = {})
```

The `overrideImages` is a dictionary of the monument token to the `PIL.Image`, for example:
```py
from PIL import Image 

images = {
    "outpost" : Image.load("outpostImage.png")
}
await socket.getMap(overrideImages = images)
```
The possible codes are as follows:
```
train_tunnel_display_name
supermarket
mining_outpost_display_name
gas_station
fishing_village_display_name
large_fishing_village_display_name
lighthouse_display_name
excavator
water_treatment_plant_display_name
train_yard_display_nam
outpost
bandit_camp
junkyard_display_name
dome_monument_name
satellite_dish_display_name
power_plant_display_name
military_tunnels_display_name
airfield_display_name
launchsite
sewer_display_name
oil_rig_small
large_oil_rig
underwater_lab
```
(If you do not use a valid code nothing will happen)

You can then call `.show()` or `.save("name.png")` to show or save it respectively