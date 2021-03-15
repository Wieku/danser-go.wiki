```json
"Audio": {
	"GeneralVolume": 0.5,
	"MusicVolume": 0.5,
	"SampleVolume": 0.5,
	"Offset": 0,
	"HitsoundPositionMultiplier": 1,
	"IgnoreBeatmapSamples": false,
	"IgnoreBeatmapSampleVolume": false,
	"BeatScale": 1.2,
	"BeatUseTimingPoints": false,
	"Linux/Unix": {
		"BassPlaybackBufferLength": 100,
		"BassDeviceBufferLength": 10,
		"BassUpdatePeriod": 5
	}
}
```

* **GeneralVolume (Number):** Multiplier for **MusicVolume** and **SampleVolume**. (0-1) <br><br>
* **MusicVolume (Number):** Music percentage. (0-1) <br><br>
* **SampleVolume (Number):** Sample percentage. (0-1) <br><br>
* **Offset (Number):** Music offset in milliseconds. <br><br>
* **HitsoundPositionMultiplier (Number):** Moves hitsounds, More = Right, Less = Left. (2 Max) <br><br>
* **IgnoreBeatmapSamples (True/False):** Enable/Disable beatmaps hitsound samples. <br><br>
* **IgnoreBeatmapSampleVolume (True/False):** Ignores changes in sample volume made by the map. <br><br>
* **BeatScale (Number):** How much beat dependent thing should be scaled. (1 Min) <br><br>
* **BeatUseTimingPoints (True/False):** Enables/Disables using beatmap timing points for beat instead of music. <br><br>
### Linux/Unix:
* **BassPlaybackBufferLength (Number):** <br><br>
* **BassDeviceBufferLength (Number):** <br><br>
* **BassUpdatePeriod (Number):** <br><br>