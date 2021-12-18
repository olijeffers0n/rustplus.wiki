# Getting Team Info

Calling `get_team_info()` returns a `RustTeamInfo` object:
```py
class RustTeamInfo:

    fields:
        leaderSteamId
        members : List[RustTeamMember]
        mapNotes : List[RustTeamNote]
        leaderMapNotes : List[RustTeamNote]

class RustTeamMember:

    fields:
        steamId
        name
        x
        y
        isOnline
        spawnTime
        isAlive
        deathTime

class RustTeamNote:

    fields:
        type
        x
        y
```