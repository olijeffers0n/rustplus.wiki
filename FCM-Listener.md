# FCM Listener

The server will send FCM notifications when certain requests or events happen in game. These can be detected in code with an FCM listener class.

### Example Usage:

```py
from rustplus import FCMListener
import json

with open("rustplus.py.config.json", "r") as input_file:
    fcm_details = json.load(input_file)

class FCM(FCMListener):
    
    def on_notification(self, obj, notification, data_message):
        print(notification)
        
FCM(fcm_details).start()
```

This will call the `on_notification` function everytime a message is received. `rustplus.py.config.json` is the output of the `rust_cli`, see [here](https://github.com/olijeffers0n/rustplus/wiki/Getting-Player-Tokens)
