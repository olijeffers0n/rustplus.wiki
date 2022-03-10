# Getting the map

Calling `socket.get_map()` returns a PIL image of the map, but you can customise what you want the map formatted to:

```py
socket.get_map(add_icons : bool, add_events : bool, add_vending_machines: bool, override_images = {})
```

The `overrideImages` is a dictionary of the monument token to the `PIL.Image`, for example:
```py
from PIL import Image

images = {
    "outpost" : Image.open("outpostImage.png")
}
await socket.get_map(override_images = images)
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
abandoned_cabins
harbor_display_name
harbor_2_display_name
AbandonedMilitaryBase
stables_a
mining_quarry_hqm_display_name
```
I might have missed some so if you run:
```py
for monument in (await rust_socket.get_raw_map_data()).monuments:
    print(monument.token)
```
You will get all present monuments on the current map

(If you do not use a valid code nothing will happen)

### Saving

It returns a PIL Image, you can then call `.show()` or `.save("name.png")` to show or save it respectively