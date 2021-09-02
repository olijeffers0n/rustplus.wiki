# Getting Player Tokens

This is where it gets a bit finnicky. The Steam ID is unique to your steam account, so can be used for any server you connect to. However, the `PlayerToken` is unique to each server & player. There are two ways to get this data:

### __As a server Admin / Owner:__
You can go to the server files where you will find a database called player.tokens.db containing all of these codes. You can use a tool such as [this](https://sqlitebrowser.org/) to get the codes, or access them programmatically.

### __As a player:__
You can use the [tool](https://github.com/liamcottle/rustplus.js#using-the-command-line-tool) that Liam Cottle made to get the Player Token When you pair a server. This also gives you the IP address and the port. You must have npm installed and run this, which is annoying, however his tool is very effective:

1) Run `npx @liamcottle/rustplus.js fcm-register` Note: You must have Google Chrome installed to use `fcm-register`

2) You will be prompted to log into your steam account via the facepunch website

3) Run `npx @liamcottle/rustplus.js fcm-listen`

4) Leave this window open, then go onto the server you would like information for and send a pairing notification from in-game. You should get a response like this:

    ```
    {
    img: '',
    port: 'port',                       <-----Server Port
    ip: 'your-server-ip',               <-----Server IP
    name: "your-server-name",
    id: 'xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx',
    type: 'server',
    url: '',
    desc: 'your-server-description',
    playerId: 'your-steam-id',          <-----Steam ID
    playerToken: 'your-player-token'    <-----Player Token
    }
    ```
5) You can then use these details in the Python Wrapper here:

    ```py
    rust_socket = RustSocket("IPADDRESS",  "PORT", 64BITSTEAMID, PLAYERTOKEN)
    ```
