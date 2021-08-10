# Getting Team Info

Calling `getTeamInfo()` returns an `AppTeamInfo` object:
```
message AppTeamInfo {

	required uint64 leaderSteamId = 1
	repeated Member members = 2
	repeated Note mapNotes = 3
	repeated Note leaderMapNotes = 4

	message Member {
		required uint64 steamId = 1
		required string name = 2
		required float x = 3
		required float y = 4
		required bool isOnline = 5
		required uint32 spawnTime = 6
		required bool isAlive = 7
		required uint32 deathTime = 8
	}

	message Note {
		required int32 type = 2
		required float x = 3
		required float y = 4
	}

}
```