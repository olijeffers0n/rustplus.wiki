# Getting Team Chat

Calling `get_team_chat()` returns a list of `RustChatMessage` objects which have the fields:

```py
class RustChatMessage:

    fields:
        steamId
        name
        message
        colour
        time
```