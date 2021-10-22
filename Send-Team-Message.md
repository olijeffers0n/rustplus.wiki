# Sending Team chat messages

Call `sendTeamMessage()` with the parameters being the text of the message you are sending:

```py
await socket.sendTeamMessage("Rustplus.py is epic!")
```

NOTE: it will appear as if it came from whoever's player token is being used

This returns a `RustSuccess` object if it was successfully sent