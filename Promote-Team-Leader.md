# Promoting a Player

Simply call `promoteToTeamLeader(STEAMID)` with the parameter being the steamID of the target player.

Returns a `RustSuccess` object if it succeeds:

```py
class RustSuccess:

    fields:
        seq
        success
```