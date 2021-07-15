# Default values:
```json
"Graphics": {
	"Width": 1920,
	"Height": 1080,
	"WindowWidth": 1440,
	"WindowHeight": 810,
	"Fullscreen": true,
	"VSync": false,
	"FPSCap": 0,
	"MSAA": 0,
	"ShowFPS": true,
	"Experimental": {
		"UsePersistentBuffers": false
	}
}
```

# Options

### Width (Type: Integer)
  Fullscreen window width. <br><br>

### Height (Type: Integer)
  Fullscreen window height. <br><br>

### WindowWidth (Type: Integer)
  Windowed window width. <br><br>

### WindowHeight (Type: Integer)
  Windowed window height. <br><br>

### Fullscreen (Type: Boolean, Range: true/false)
  Enables/Disables fullscreen mode. <br><br>

### VSync (Type: Boolean, Range: true/false)
  Enables/Disables Vertical Synchronization. <br><br>

### FPS Cap (Type: Integer)
  Sets a cap for FPS. (0 is Unlimited) <br><br>

### MSAA (Type: Integer, Range: 0-16)
  Anti-aliasing multipler. (0 - 16) <br><br>

### ShowFPS (Type: Boolean, Range: true/false)
  Enables/Disables fps counter in the corner. <br><br>

## Experimental:

### UsePersistentBuffers (Type: Boolean, Range: true/false)

  Use persistent buffering for sprite batching. Uses more graphics memory but may speed up rendering on powerful machines.
