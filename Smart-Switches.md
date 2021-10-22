# Smart Switches

```py
await socket.turnOffSmartSwitch(ENTITYID : int)
await socket.turnOnSmartSwitch(ENTITYID : int)
```

Pass the entity ID of the smart switch to toggle it on/off. These return `RustSuccess` objects if the switch was successfully toggled