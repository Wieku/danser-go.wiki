# Default values:
```json
"Gameplay": {
	"HitErrorMeter": {
		"Show": true,
		"Scale": 1,
		"Opacity": 1,
		"ShowUnstableRate": true,
		"UnstableRateScale": 1
	},
	"Score": {
		"Show": true,
		"Scale": 1,
		"Opacity": 1,
		"ProgressBar": "Pie",
		"ShowGradeAlways": false
	},
	"HpBar": {
		"Show": true,
		"Scale": 1,
		"Opacity": 1
	},
	"ComboCounter": {
		"Show": true,
		"Scale": 1,
		"Opacity": 1
	},
	"PPCounter": {
		"Show": true,
		"Scale": 1,
		"Opacity": 1,
		"XPosition": 5,
		"YPosition": 150,
		"Align": "CentreLeft",
		"ShowInResults": true
	},
	"KeyOverlay": {
		"Show": true,
		"Scale": 1,
		"Opacity": 1
	},
	"ScoreBoard": {
		"Show": true,
		"Scale": 1,
		"Opacity": 1,
		"HideOthers": false
	},
	"Mods": {
		"Show": true,
		"Scale": 1,
		"Opacity": 1,
		"HideInReplays": false,
		"FoldInReplays": false
	},
	"Boundaries": {
		"Enabled": true,
		"BorderThickness": 1,
		"BorderFill": 1,
		"BorderColor": {
			"Hue": 0,
			"Saturation": 0,
			"Value": 1
		},
		"BorderOpacity": 1,
		"BackgroundColor": {
			"Hue": 0,
			"Saturation": 1,
			"Value": 0
		},
		"BackgroundOpacity": 0.5
	},
	"ShowResultsScreen": true,
	"ResultsScreenTime": 5,
	"ShowWarningArrows": true,
	"FlashlightDim": 1
}
```

# Options

### HitErrorMeter:
**Show (Type: Boolean, Range: `true`/`false`):** <br>   Shows/Hides the hit error meter. <br><br>
**Scale (Type: Decimal, Range: `0`..`1`):** <br>   Scale multiplier for the hit error meter. <br><br>
**Opacity (Type: Decimal, Range: `0`..`1`):** <br>   Opacity for the hit error meter. <br><br>
**ShowUnstableRate (Type: Boolean, Range: `true`/`false`):** <br>   Shows/Hides the unstable rate. <br><br>
**UnstableRateScale (Type: Decimal, Range: `0`..`1`):** <br>   Scale multiplier for the unstable rate. <br><br>

### Score:
**Show (Type: Boolean, Range: `true`/`false`):** <br>   Shows/Hides the score. <br><br>
**Scale (Type: Decimal, Range: `0`..`1`):** <br>   Scale multiplier for the score. <br><br>
**Opacity (Type: Decimal, Range: `0`..`1`):** <br>   Opacity for the score. <br><br>
**ProgressBar (Text):** <br>   Determines how the progress bar looks. (Bar/Pie) <br><br>
**ShowGradeAlways (Type: Boolean, Range: `true`/`false`):** <br>   Shows/Hides grade in top right corner. <br><br>

### HpBar:
**Show (Type: Boolean, Range: `true`/`false`):** <br>   Shows/Hides the HP Bar. <br><br>
**Scale (Type: Decimal, Range: `0`..`1`):** <br>   Scale multiplier for the HP Bar. <br><br>
**Opacity (Type: Decimal, Range: `0`..`1`):** <br>   Opacity for the HP Bar. <br><br>

### ComboCounter:
**Show (Type: Boolean, Range: `true`/`false`):** <br>   Shows/Hides the combo. <br><br>
**Scale (Type: Decimal, Range: `0`..`1`):** <br>   Scale multiplier for the combo. <br><br>
**Opacity (Type: Decimal, Range: `0`..`1`):** <br>   Opacity for the combo. <br><br>

### PPCounter:
**Show (Type: Boolean, Range: `true`/`false`):** <br>   Shows/Hides the PP Counter. <br><br>
**Scale (Type: Decimal, Range: `0`..`1`):** <br>   Scale multiplier for the PP Counter. <br><br>
**Opacity (Type: Decimal, Range: `0`..`1`):** <br>   Opacity for the PP Counter. <br><br>
**XPosition (Type: Integer):** <br>   Determines the X position for the PP counter. <br><br>
**YPosition (Type: Integer):** <br>   Determines the Y position for the PP counter. <br><br>
**Align (Text):** <br> ``Determines alingment for the PP counter. (Example: "CentreLeft") <br><br>
**ShowInResults (Type: Boolean, Range: `true`/`false`):** <br>   Determines if the PP counter will be shown on the results screen. <br><br>

### KeyOverlay
**Show (Type: Boolean, Range: `true`/`false`):** <br>   Shows/Hides the key overlay. <br><br>
**Scale (Type: Decimal, Range: `0`..`1`):** <br>   Scale multiplier for the key overlay. <br><br>
**Opacity (Type: Decimal, Range: `0`..`1`):** <br>   Opacity for the key overlay. <br><br>

### ScoreBoard
**Show (Type: Boolean, Range: `true`/`false`):** <br>   Shows/Hides the scoreboard. <br><br>
**Scale (Type: Decimal, Range: `0`..`1`):** <br>   Scale multiplier for the scoreboard. <br><br>
**Opacity (Type: Decimal, Range: `0`..`1`):** <br>   Opacity for the scoreboard. <br><br>
**HideOthers (Type: Boolean, Range: `true`/`false`):** <br>   Show only the player in the scoreboard. <br><br>

### Mods
**Show (Type: Boolean, Range: `true`/`false`):** <br>   Shows/Hides the mods. <br><br>
**Scale (Type: Decimal, Range: `0`..`1`):** <br>   Scale multiplier for the mods. <br><br>
**Opacity (Type: Decimal, Range: `0`..`1`):** <br>   Opacity for the mods. <br><br>
**HideInReplays (Type: Boolean, Range: `true`/`false`):** <br>   Shows mods at the beginning and hides them at the start of drain time in replays. <br><br>
**FoldInReplays (Type: Boolean, Range: `true`/`false`):** <br>   Mod icons are closer to each other like in play mode. <br><br>

### Boundaries
**Enabled (Type: Boolean, Range: `true`/`false`):** <br>   Enables/Disables the boundaries. <br><br>
**BorderThickness (Number):** <br>   Thickness of the boundaries. <br><br>
**BorderFill (Number):** <br>   Determines the filling of the boundaries. (Max 1) <br><br>
**BorderColor (HSV):** <br>   Determines the color for the boundaries in HSV. <br><br>
**BorderOpacity (Type: Decimal, Range: `0`..`1`):** <br>   Opacity for the boundaries. <br><br>
**BackgroundColor (HSV):** <br>   Determines the color of the inside of the boundaries. <br><br>
**BackgroundOpacity (Type: Decimal, Range: `0`..`1`):** <br>   Opacity of the inside of the boundaries. <br><br>

### Other
**ShowResultsScreen (Type: Boolean, Range: `true`/`false`):** <br>   Shows the results screen after the play if set to `true`. <br><br>
**ResultsScreenTime (Type: Float, Range: `0`..`1`.797e+308):** <br>   The amount of time to show the results screen. <br><br>
**ShowWarningArrows (Type: Boolean, Range: `true`/`false`):** <br>   Shows warning arrows before the next drain section to signal the resume of gameplay if set to `true`. <br><br>
**FlashlightDim (Type: Decimal, Range: `0`..`1`):** <br>   The percentage of dim for the dim area when playing with the flashlight mod. <br><br>
# Options

### HitErrorMeter:
**Show (Type: Boolean, Range: `true`/`false`):** <br>   Shows/Hides the hit error meter. <br><br>
**Scale (Type: Decimal, Range: `0`..`1`):** <br>   Scale multiplier for the hit error meter. <br><br>
**Opacity (Type: Decimal, Range: `0`..`1`):** <br>   Opacity for the hit error meter. <br><br>
**ShowUnstableRate (Type: Boolean, Range: `true`/`false`):** <br>   Shows/Hides the unstable rate. <br><br>
**UnstableRateScale (Type: Decimal, Range: `0`..`1`):** <br>   Scale multiplier for the unstable rate. <br><br>

### Score:
**Show (Type: Boolean, Range: `true`/`false`):** <br>   Shows/Hides the score. <br><br>
**Scale (Type: Decimal, Range: `0`..`1`):** <br>   Scale multiplier for the score. <br><br>
**Opacity (Type: Decimal, Range: `0`..`1`):** <br>   Opacity for the score. <br><br>
**ProgressBar (Text):** <br>   Determines how the progress bar looks. (Bar/Pie) <br><br>
**ShowGradeAlways (Type: Boolean, Range: `true`/`false`):** <br>   Shows/Hides grade in top right corner. <br><br>

### HpBar:
**Show (Type: Boolean, Range: `true`/`false`):** <br>   Shows/Hides the HP Bar. <br><br>
**Scale (Type: Decimal, Range: `0`..`1`):** <br>   Scale multiplier for the HP Bar. <br><br>
**Opacity (Type: Decimal, Range: `0`..`1`):** <br>   Opacity for the HP Bar. <br><br>

### ComboCounter:
**Show (Type: Boolean, Range: `true`/`false`):** <br>   Shows/Hides the combo. <br><br>
**Scale (Type: Decimal, Range: `0`..`1`):** <br>   Scale multiplier for the combo. <br><br>
**Opacity (Type: Decimal, Range: `0`..`1`):** <br>   Opacity for the combo. <br><br>

### PPCounter:
**Show (Type: Boolean, Range: `true`/`false`):** <br>   Shows/Hides the PP Counter. <br><br>
**Scale (Type: Decimal, Range: `0`..`1`):** <br>   Scale multiplier for the PP Counter. <br><br>
**Opacity (Type: Decimal, Range: `0`..`1`):** <br>   Opacity for the PP Counter. <br><br>
**XPosition (Type: Integer):** <br>   Determines the X position for the PP counter. <br><br>
**YPosition (Type: Integer):** <br>   Determines the Y position for the PP counter. <br><br>
**Align (Text):** <br> ``Determines alingment for the PP counter. (Example: "CentreLeft") <br><br>
**ShowInResults (Type: Boolean, Range: `true`/`false`):** <br>   Determines if the PP counter will be shown on the results screen. <br><br>

### KeyOverlay
**Show (Type: Boolean, Range: `true`/`false`):** <br>   Shows/Hides the key overlay. <br><br>
**Scale (Type: Decimal, Range: `0`..`1`):** <br>   Scale multiplier for the key overlay. <br><br>
**Opacity (Type: Decimal, Range: `0`..`1`):** <br>   Opacity for the key overlay. <br><br>

### ScoreBoard
**Show (Type: Boolean, Range: `true`/`false`):** <br>   Shows/Hides the scoreboard. <br><br>
**Scale (Type: Decimal, Range: `0`..`1`):** <br>   Scale multiplier for the scoreboard. <br><br>
**Opacity (Type: Decimal, Range: `0`..`1`):** <br>   Opacity for the scoreboard. <br><br>
**HideOthers (Type: Boolean, Range: `true`/`false`):** <br>   Show only the player in the scoreboard. <br><br>

### Mods
**Show (Type: Boolean, Range: `true`/`false`):** <br>   Shows/Hides the mods. <br><br>
**Scale (Type: Decimal, Range: `0`..`1`):** <br>   Scale multiplier for the mods. <br><br>
**Opacity (Type: Decimal, Range: `0`..`1`):** <br>   Opacity for the mods. <br><br>
**HideInReplays (Type: Boolean, Range: `true`/`false`):** <br>   Shows mods at the beginning and hides them at the start of drain time in replays. <br><br>
**FoldInReplays (Type: Boolean, Range: `true`/`false`):** <br>   Mod icons are closer to each other like in play mode. <br><br>

### Boundaries
**Enabled (Type: Boolean, Range: `true`/`false`):** <br>   Enables/Disables the boundaries. <br><br>
**BorderThickness (Type: Integer):** <br>   Thickness of the boundaries. <br><br>
**BorderFill (Type: Integer):** <br>   Determines the filling of the boundaries. (Max 1) <br><br>
**BorderColor (HSV):** <br>   Determines the color for the boundaries in HSV. <br><br>
**BorderOpacity (Type: Decimal, Range: `0`..`1`):** <br>   Opacity for the boundaries. <br><br>
**BackgroundColor (HSV):** <br>   Determines the color of the inside of the boundaries. <br><br>
**BackgroundOpacity (Type: Decimal, Range: `0`..`1`):** <br>   Opacity of the inside of the boundaries. <br><br>

### Other
**ShowResultsScreen (Type: Boolean, Range: `true`/`false`):** <br>   Shows the results screen after the play if set to `true`. <br><br>
**ResultsScreenTime (Type: Integer):** <br>   The amount of time to show the results screen. <br><br>
**ShowWarningArrows (Type: Boolean, Range: `true`/`false`):** <br>   Shows warning arrows before the next drain section to signal the resume of gameplay if set to `true`. <br><br>
**FlashlightDim (Type: Decimal, Range: `0`..`1`):** <br>   The percentage of dim for the dim area when playing with the flashlight mod. <br><br>
