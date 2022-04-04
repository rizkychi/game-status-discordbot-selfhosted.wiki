Game Status Discord Bot can run multiple instances of server status bots. Below is an example of three instances running on three different Discord Guilds. Obviously, strings such as "BOT1" are replaced with whats outlined in [Configuration](https://github.com/rizkychi/game-status-discordbot-selfhosted/wiki/Configuration).

```json
	"instances": [
		{
			"discordBotTocken" : "BOT1",
			"serverStatusChanelId" : "CHANNEL1",
			
			"server_type" : "minecraft",
			"server_host" : "play.minecraft.net",
			"server_port" : "25565",
			
			"server_name" : "Minecraft Server",
			"server_author" : "Minecraft Server Status",
			"server_logo" : "https://i.imgur.com/CzjEUNH.jpeg",
			"server_color" : "#42C2FF",
			
			"steam_btn" : false,
			"minimal" : false,
			"server_enable_playerlist" : true,
			"server_enable_graph" : true
		},
		{
			"discordBotTocken" : "BOT2",
			"serverStatusChanelId" : "CHANNEL2",
			
			"server_type" : "fivem",
			"server_host" : "play.fivem.net",
			"server_port" : "30120",
			
			"server_name" : "FiveM Server",
			"server_author" : "FiveM Server Status",
			"server_logo" : "https://i.imgur.com/CzjEUNH.jpeg",
			"server_color" : "#42C2FF",
			
			"steam_btn" : false,
			"minimal" : false,
			"server_enable_playerlist" : true,
			"server_enable_graph" : true
		},
		{
			"discordBotTocken" : "BOT3",
			"serverStatusChanelId" : "CHANNEL3",
			
			"server_type" : "minecraft",
			"server_host" : "play.minecraft.net",
			"server_port" : "25565",
			
			"server_name" : "Simple Minecraft Server",
			"server_author" : "Simple Minecraft Server Status",
			"server_logo" : "https://i.imgur.com/CzjEUNH.jpeg",
			"server_color" : "#42C2FF",
			
			"steam_btn" : false,
			"minimal" : true,
			"server_enable_playerlist" : false,
			"server_enable_graph" : false
		}
```

### 🚩 Known Issues
It has been reported that running this bot with multiple instances results in the bot instance crashing after an hour or two. These reports are relatively inconsistent, and can be related to operating system issues.