# Default values:
```json
"General": {
	"OsuSongsDir": "C:\\Users\\User\\AppData\\Local\\osu!\\Songs",
	"OsuSkinsDir": "C:\\Users\\User\\AppData\\Local\\osu!\\Skins",
	"DiscordPresenceOn": true,
	"UnpackOszFiles": true
}
```

# Options

### OsuSongsDir (Type: String)
  Path to the folder with your osu! songs. (Needs double backslashes!) <br><br>

### OsuSkinsDir (Type: String)
  Path to the folder with your osu! skins. (Needs double backslashes!) <br><br>

### DiscordPresenceOn (Type: Boolean, Range: true/false)
  Enables/Disables rich presence for Danser in Discord. <br><br>

### UnpackOszFiles (Type: Boolean, Range: true/false)
  Enables/Disables unpacking beatmap packages (.osz files) in Songs directory.<br>
  osu! may complain about Songs directory tampering.<br><br>