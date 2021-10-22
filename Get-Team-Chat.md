# Getting Team Chat

Calling `getTeamChat()` returns a list of `RustChatMessage` objects which have the fields:

```py
class RustChatMessage:

    fields:
        steamId
        name
        message
        colour
        time
```