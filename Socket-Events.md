# Socket Events

```py
from rustplus import RustSocket, EntityEvent, TeamEvent, ChatEvent

@rust_socket.entity_event(ENTITYID)
async def alarm(event : EntityEvent):
  value = "On" if event.value else "Off"
  print(f"{entity_type_to_string(event.type)} has been turned {value}")

@rust_socket.team_event
async def team(event : TeamEvent):
  print(f"The team leader's steamId is: {event.teamInfo.leaderSteamId}")

@rust_socket.chat_event
async def chat(event : ChatEvent):
  print(f"{event.message.name}: {event.message.message}")
```

There are currently three types of events, `entity_event`, `team_event` and `chat_event`. Entity events get called when a change to a Smart Switch/Alarm or Storage Monitor occurs. Team Events are called when a change to a team happens. Chat Events are called when a message is sent in team chat.

The usage is very simple, but make sure you use a correct `ENTITYID` to register the entity event. You will also most likely want to use `#hang` if using them in a script

An `EntityEvent` has the following data:
```
  type : int
  entityId : int 
  value : bool
  capacity : int
  hasProtection : bool
  protectionExpiry : int
  items : List[Item]
```

A `TeamEvent`:
```
  playerId : int
  teamInfo : RustTeamInfo
```

And a `ChatEvent`:
```
  message: RustChatMessage
```