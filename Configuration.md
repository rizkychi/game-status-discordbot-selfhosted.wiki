Open `src/config.json` in your favorite text editor.

```sh
nano config.json
````
## Global
### "webServerHost"
The IP that the web server will be created on. If you're having issues with your player graph not showing up, change this to your public IP.

### "webServerPort"
The port that the web server will be opened on. If you're having issues with your player graph not showing up, make sure this port is accessible from the internet.

### "statusUpdateTime"
How often the bot updates the server status message, in seconds. Its not recommended to go below 60 seconds, due to Discord API limitations.

### "timezone"
The timezone bases itself off of the operating systems time. This can be adjusted with timezone, to match the desired time for the demographic/server location.
```
[hour, minute]

For example:
[-5, 0]
will subtract 5 hours from the operating system's base time
```

### "format24h"
Whether or not to display time in 24 hour format or 12 hour format.
```lua
false = 12 hr
true = 24 hr
```

## Instances
This is an array of bot instances that can display server status information across multiple discord bots. Further documentation in [Instance Configuration](https://github.com/rizkychi/game-status-discordbot-selfhosted/wiki/Instance-Configuration)

### "discordBotTocken"
The Discord Bot Token for your bot. Make sure you've created a bot that has joined the server you're attempting to configure this for.

Tokens follow a format like such:
`MjE5NTE5OTk0MDUxMDM1MTQ3.CqTCYw.SFAbKtfK3ydTy1jx2-fTHUJqsPo`

### "serverStatusChanelId"
The channel the bot will be sending/updating messages to.

Channel IDs follow a format like such:
`219559668236681216`

![Discord Channel ID Copy](https://docs.discordsrv.com/images/copy_channel_id.png)

### "server_type"
The type of server the bot is status monitoring. Used for determining the [gamedig protocol](https://github.com/gamedig/node-gamedig#games-list) to ping the monitored server with. Display of this can be disabled by setting ["minimal"](https://github.com/rizkychi/game-status-discordbot-selfhosted/wiki/Configuration#minimal) to true.

### "server_host" and "server_port"
The IP and port for the gameserver being monitored. Display of this IP can be disabled by setting ["minimal"](https://github.com/rizkychi/game-status-discordbot-selfhosted/wiki/Configuration#minimal) to true.

### "server_name"
The name of the status instance.

### "server_author"
The author of the Discord embed.

### "server_logo"
Image that appears next to author of the Discord embed.

### "server_color"
Color of the Discord embed. Must be HEX.

### "steam_btn"
Displays a "Connect" button, and propmpts user with a link once clicked. Format: `steam://conect/(ip):(port)`

### "minimal"
Displays a less information dense version of the embed panel. Disables ["server_type"](https://github.com/rizkychi/game-status-discordbot-selfhosted/wiki/Configuration#server_type), ["server_host"](https://github.com/rizkychi/game-status-discordbot-selfhosted/wiki/Configuration#server_host-and-server_port), ["server_port"](https://github.com/rizkychi/game-status-discordbot-selfhosted/wiki/Configuration#server_host-and-server_port)

### "server_enable_playerlist"
Whether or not to display a playerlist within the embed. Limits past a few players.

### "server_enable_graph"
Whether or not to display a player count graph. Displays 1 day worth of information. Graph color will match Discord Embed color.



***


Below is an example of a configured instance, pretty much how it come default in the configuration. Labeled are the fields in which are filled from the config.

![Instance Example](http://img.firav.us/images/2022/04/04/Discord_2022-04-04_18-15-48.png)

_Note: server_game is server_type in config_