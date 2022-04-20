Put desired .osr files in `replays` folder and run the app with additional `-knockout` flag

`Knockout.Mode` setting options:
* `0` - Players get knocked out when they lose a combo to a miss or slider break (similar to Sudden Death mod)
* `1` - Players get knocked out as in `0` but only when they reached their max combo on the map
* `2` - Players won't get knocked out, just a replay showcase
* `3` - `2` but players hit results other than 300's will be shown on the map (colored the same as their name)
* `4` - Players get knocked out when they lose their accuracy (similar to Perfect mod)
# Default values
```json
"Knockout": {
		"Mode": 0,
		"GraceEndTime": -10,
		"BubbleMinimumCombo": 200,
		"ExcludeMods": "",
		"HideMods": "",
		"MaxPlayers": 50,
		"RevivePlayersAtEnd": false,
		"LiveSort": true,
		"SortBy": "Score",
		"HideOverlayOnBreaks": false,
		"MinCursorSize": 3,
		"MaxCursorSize": 7,
		"AddDanser": false,
		"DanserName": "danser"
	},
```
# Options

| Option | Type | Range | Description |
| --- | --- | --- | --- |
| Mode | Integer | 0-4 | 
| GraceEndTime | Integer | N/A | Players won't get knocked out if they break combo before this value (in seconds)  
| BubbleMinimumCombo | Integer | N/A | Players won't get knocked out if their current combo is below this value
| ExcludeMods | String | N/A | Exclude replays with these mods
| HideMods | String | N/A | Hides these mods in the knockout overlay
| MaxPlayers | Integer | N/A | Maximum number of plays used 
| RevivePlayersAtEnd | Boolean | true/false | Enables/Disables knocked out players reappearing at the end of the map
| LiveSort | Boolean | true/false | Enables/Disables players being sorted while the map is playing
| SortBy | String | Score/Accuracy | What to sort plays by
| HideOverlayOnBreaks | Boolean | true/false | Enables/Disables the knockout overlay during breaks
| MinCursorSize | Integer | N/A | The size of the cursor at the start of the map
| MaxCursorSize | Integer | N/A | The size of the cursor when all other players are knocked out. The cursor will be between min and max cursorsize depending on how many players are knocked out
| AddDanser | Boolean | true/false | Enables/Disables danser appearing in knockouts
| DanserName | String | N/A | The name danser uses in knockouts or when the auto mod is used