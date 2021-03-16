# Default values:
```json
"Skin": {
	"CurrentSkin": "default",
	"UseColorsFromSkin": false,
	"Cursor": {
		"UseSkinCursor": false,
		"Scale": 1,
		"ForceLongTrail": false,
		"LongTrailLength": 2048,
		"LongTrailDensity": 1
	}
}
```

# Options

### CurrentSkin (Type: String)
  Sets the skin used. (Needs a name of the folder with the skin from the folder with the skins)

### UseColorsFromSkin (Type: Boolean, Range: true/false)
  Determines if colors from skin.ini will be used.

## Cursor:

### UseSkinCursor (Type: Boolean, Range: true/false)
  Determines if the cursor from the skin will be used. Disabling this enables danser cursor.

### Scale (Type: Decimal)
  Scale multiplier for the cursor.

### ForceLongTrail (Type: Boolean, Range: true/false)
  Forces long trail for any cursor.

### LongTrailLength (Type: Integer)
  Determines the length for the trail when **ForceLongTrail** is **true**

### LongTrailDensity (Type: Integer)
  Determines the density for the trail when **ForceLongTrail** is **true**