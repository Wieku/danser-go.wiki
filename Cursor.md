# Default values:
```json
"Cursor": {
	"TrailStyle": 1,
	"Style23Speed": 0.18,
	"Style4Shift": 0.5,
	"Colors": {
		"EnableRainbow": true,
		"RainbowSpeed": 8,
		"BaseColor": {
			"Hue": 0,
			"Saturation": 1,
			"Value": 1
		},
		"EnableCustomHueOffset": false,
		"HueOffset": 0,
		"FlashToTheBeat": false,
		"FlashAmplitude": 0
	},
	"EnableCustomTagColorOffset": true,
	"TagColorOffset": -36,
	"EnableTrailGlow": true,
	"EnableCustomTrailGlowOffset": true,
	"TrailGlowOffset": -36,
	"ScaleToCS": false,
	"CursorSize": 18,
	"CursorExpand": false,
	"ScaleToTheBeat": false,
	"ShowCursorsOnBreaks": true,
	"BounceOnEdges": false,
	"TrailScale": 1,
	"TrailEndScale": 0.4,
	"TrailDensity": 0.5,
	"TrailMaxLength": 2000,
	"TrailRemoveSpeed": 1,
	"GlowEndScale": 0.4,
	"InnerLengthMult": 0.9,
	"AdditiveBlending": true,
	"CursorRipples": true
}
```

# Options

### TrailStyle (Type: Integer, Range 1..4)

  Changes between different trail styles.

  Available styles:

   `1` - Unified color

   `2` - Distance-based rainbow

   `3` - Time-based rainbow

   `4` - Constant gradient

### Style23Speed (Type: Decimal)

  Determines the speed for styles 2 & 3.

### Style4Shift (Type: Decimal)

  Determines the shift for style 4.

  Value of 1 means that hue at the end of the trail will be shifted by 360°

## Colors:

### EnableRainbow (Type: Boolean, Range: true/false)

  Enables/Disables rainbow for the cursor.

### RainbowSpeed (Type: Integer)

  Determines the speed for the rainbow.

### BaseColor (Type: HSV)

  Determines the starting color for the cursor.

### EnableCustomHueOffset (Type: Boolean, Range: true/false)

  Enables/Disables custom hue offset.

### HueOffset (Type: Integer)

  Determines the hue offset.

### FlashToTheBeat (Type: Boolean, Range: true/false)

  Enables/Disables flashing to the beat.

### FlashAmplitude (Type: Integer)

  Determines the amplitude for the flashing to the beat.

##

### EnableCustomTagColorOffset (Type: Boolean, Range: true/false)
  Enables/Disables custom tag color offset.

### TagColorOffset (Type: Integer)
  Determines the custom tag color offset.

### EnableTrailGlow (Type: Boolean, Range: true/false)
  Enables/Disables trail glow.

### EnableCustomTrailGlowOffset (Type: Boolean, Range: true/false)
  Enables/Disables custom trail glow offset.

### TrailGlowOffset (Type: Integer)
  Determines the custom trail glow offset.

### ScaleToCS (Type: Boolean, Range: true/false)
  Enables/Disables scaling cursor with circle-size. (Works like auto-cursor size in osu!)

### CursorSize (Type: Integer)
  Determines the size of the cursor.

### CursorExpand (Type: Boolean, Range: true/false)
  Enables/Disables cursor expanding on click.

### ScaleToBeat (Type: Boolean, Range: true/false)
  Enables/Disables scaling the cursor to the beat.

### ShowCursorOnBreaks (Type: Boolean, Range: true/false)
  Shows/Hides the cursor on breaks.

### BounceOnEdges (Type: Boolean, Range: true/false)
  Enables/Disables cursor bouncing on edges.

###  TrailScale (Type: Decimal)
  Determines the scale multiplier for the cursor trail.

### TrailEndScale (Type: Decimal)
  Determines the scale multiplier for the cursor trail end.

### TrailDensity (Type: Decimal)
  Determines the density for the cursor trail.

### TrailMaxLength (Type: Integer)
  Determines the maximum length for the cursor trail.

### TrailRemoveSpeed (Type: Decimal)
  Determines the removal speed for the cursor trail.

### GlowEndScale (Type: Decimal)
  Determines the scale for the cursor trail glow end.

### InnerLengthMult (Type: Decimal)
  Multiplier for the cursor trail inner length.

### AdditiveBlending (Type: Boolean, Range: true/false)
  Enables/Disables additive blending for the cursor trail.

### CursorRipples (Type: Boolean, Range: true/false)
  Enables/Disables cursor ripples.