# Protobuf (Protocol Buffers)

Protobuf is a data serialisation format made by google. This is how the Rust+ app communicates to the server. The Data structure used is outlined by Liam Cottle [here](https://github.com/liamcottle/rustplus.js/blob/master/rustplus.proto). This will allow you to see the structure of the response you get and how to extract data from it.

### Example:

```py
team_info = socket.getTeamInfo()
# Here we get the team info from the server which returns an 'AppTeamInfo' message

# We want to iterate through all the members so we use the '.members' to select them
for member in team_info.members:
    # Once we have the 'Member' object we can print their name using 'member.name'
    print(member.name)
    ```