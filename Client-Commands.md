# Command Usage

Commands can be triggered by the in-game team chat

To use commands, you should add a few things to your import:

```py
from rustplus import RustSocket, CommandOptions, Command
```
Then, you must change the way that you call the `RustSocket` constructor, providing the optional `command_options` argument (see below for `overruling_commands`):
```py
options = CommandOptions(prefix="!", overruling_commands = ["time"]) # Use whatever prefix you want here

socket = RustSocket("IP", "PORT", STEAMID, PLAYERTOKEN, command_options=options)
```
This tells the `RustSocket` that you intend to use commands with the socket, so will do extra listening.

To add a command, simply follow this format:
```py
@socket.command
async def hi(command : Command): 
    await socket.send_team_message(f"Hi, {command.sender_name}")
```

We are using the decorator `@socket.command` because we assigned our `RustSocket` to socket, but you can rename this as you wish. The provided `Command` argument has the following fields:
```
sender_name
sender_steamid
time
command
args
```

## `overruling_commands`
Overruling commands are those which will not need a prefix. So in that example, the message `time` without the prefix `!` will call the `time` command anyways


## RustSocket#hang()

If using commands or events in a script you will notice that the script will just finish running and not wait for commands to be run. This is the usecase for:
```py
await socket.hang()
```
WARNING - You cannot escape once you have hung the script without stopping it, but it is useful if you only want commands