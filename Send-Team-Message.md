# Sending Team chat messages

Call `send_team_message()` with the parameters being the text of the message you are sending:

```py
await socket.send_team_message("Rustplus.py is epic!")
```

NOTE: it will appear as if it came from the player who's token is being used