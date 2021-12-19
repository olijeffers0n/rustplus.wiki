# RustSocket

The Rustplus.py library uses a `RustSocket` object in order to access all the functions. Therefore, it is as simple as instanciating it:

```py
from rustplus import RustSocket

socket = RustSocket("IP", "PORT", STEAMID, PLAYERTOKEN)
```

You must then connect to the server using:
```py
await socket.connect()
```
This will open the websocket connection and allow you to send requests.

Once you are done call:
```py
await socket.close_connection()
```
in order to properly close the websocket connection