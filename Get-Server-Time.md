# Getting server time

Calling `socket.getTime()` returns a `RustTime` object:
```py
class RustTime:

    fields:
        day_length
        sunrise
        sunset
        time
```