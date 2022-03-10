# Getting Team Info

Calling `get_team_info()` returns a `RustTeamInfo` object:
```py
class RustTeamInfo:

    fields:
        leader_steam_id
        members : List[RustTeamMember]
        map_notes : List[RustTeamNote]
        leader_map_notes : List[RustTeamNote]

class RustTeamMember:

    fields:
        steam_id
        name
        x
        y
        is_online
        spawn_time
        is_alive
        death_time

class RustTeamNote:

    fields:
        type
        x
        y
```