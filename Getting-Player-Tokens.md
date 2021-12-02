# Getting Player Tokens

This is where it gets a bit finnicky. The Steam ID is unique to your steam account, so can be used for any server you connect to. However, the `PlayerToken` is unique to each server & player. There are two ways to get this data:

### __As a server Admin / Owner:__
You can go to the server files where you will find a database called player.tokens.db containing all of these codes. You can use a tool such as [this](https://sqlitebrowser.org/) to get the codes, or access them programmatically.

### __As a player:__

You can use the [RustCli](https://downgit.github.io/#/home?url=https://github.com/olijeffers0n/rustplus/tree/master/RustCli)

1) Open the folder in the command prompt.
2) Run 
```pip install -r requirements.txt```
3) Run `python rust_cli.py` 
4) It will run through the entire process, you can specify either registering or listening as an argument like this:
```
python rust_cli.py register
python rust_cli.py listen
```
5) It will open a file directory box, you must locate your `chrome.exe` for the program to pair. You must close __ALL__ Other instances of chrome open for this to work
6) Follow the instructions to log in
7) In-Game send a Rust+ pair notification and it will give you the information in the console

You can then use these details in the Python Wrapper here:

    ```py
    rust_socket = RustSocket("IPADDRESS",  "PORT", 64BITSTEAMID, PLAYERTOKEN)
    ```
