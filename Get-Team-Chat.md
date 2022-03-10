# Getting Team Chat

Calling `get_team_chat()` returns a list of `RustChatMessage` objects which have the fields:

```py
class RustChatMessage:

    fields:
        steam_id
        name
        message
        colour
        time
```