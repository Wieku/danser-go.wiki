# Default values:
```json
"Objects": {
		"DrawApproachCircles": true,
		"DrawComboNumbers": true,
		"DrawFollowPoints": true,
		"LoadSpinners": true,
		"ScaleToTheBeat": false,
		"StackEnabled": true,
		"Sliders": {
			"ForceSliderBallTexture": true,
			"DrawEndCircles": true,
			"DrawSliderFollowCircle": true,
			"DrawScorePoints": true,
			"SliderMerge": false,
			"SliderDistortions": true,
			"BorderWidth": 1,
			"Quality": {
				"CircleLevelOfDetail": 50,
				"PathLevelOfDetail": 50
			},
			"Snaking": {
				"In": true,
				"Out": true,
				"OutFadeInstant": true,
				"DurationMultiplier": 0,
				"FadeMultiplier": 0
			}
}
```
# Options

### DrawApproachCircles (Type: Boolean, Range: true/false)

  Enables/Disables the rendering of the approach circle

### DrawComboNumbers (Type: Boolean, Range: true/false)

  Enables/Disables the rendering of the combo number

### DrawFollowPoints (Type: Boolean, Range: true/false)

  Enables/Disables the rendering of the follow point

### LoadSpinner (Type: Boolean, Range: true/false)

  Enables/Disables the rendering of the spinner

### ScaleToTheBeat (Type: Boolean, Range: true/false)

  Enables/Disables scaling the circles to the beat.

### StackEnabled (Type: Boolean, Range: true/false)

  Enables/Disables circles stacking. (False causes stacked circles to act like 0 stack leniency on beatmap's settings)

## Sliders

### ForceSliderBallTexture (Type: Boolean, Range: true/false)

### DrawEndCircles (Type: Boolean, Range: true/false)

  Enables/Disables the rendering of sliderend and reverse slider circle.

### DrawSliderFollowCircle (Type: Boolean, Range: true/false)

  Enables/Disables the rendering of slider ball.

### DrawScorePoints (Type: Boolean, Range: true/false)

 Enables/Disables the rendering of the score points. (Mostly used in older skins).

### SliderMerge (Type: Boolean, Range: true/false)

  Enables/Disables the merging of slider bodies.

### SliderDistortions (Type: Boolean, Range: true/false)

  Enables/Disables slider distortions (For better representation of certain Aspire maps.)

### BorderWidth (Type: Integer)

  Set the thickness of slider's border.

## Quality

### CircleLevelOfDetail (Type: Integer)

 Set the LOD for circles

### PathLevelOfDetail (Type: Integer)

 Set the LOD for slider's path

## Snaking

### In (Type: Boolean, Range: true/false)

  Enables the snaking in for slider's body.

### Out (Type: Boolean, Range: true/false)

  Enables the snaking out for slider's body.

### DurationMultiplier (Type: Integer)

  Set the duration multiplier for slider's snaking animation (Higher values = longer time for the slider to complete its snaking animation)

### FadeMultiplier (Type: Integer)

  Set the duration multiplier for slider's fade in/out animation (Higher values = longer time for the slider to complete its fading animation)