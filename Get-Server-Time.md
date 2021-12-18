# Getting server time

Calling `socket.get_time()` returns a `RustTime` object:
```py
class RustTime:

    fields:
        day_length
        sunrise
        sunset
        time
```