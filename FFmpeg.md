# Disclaimer!
**In case you are gonna use FFmpeg only for danser, you dont need to do any of the steps to install it, danser already comes with a ffmpeg installation of its own now, follow them only if you download one of the old versions where the folder "ffmpeg" is not already inside dansers folder after its extraction.**

# Introduction
To use certain features in danser, which is background video playback and offscreen recording, you need to have ffmpeg and ffprobe CLI tools installed.

# How to install (Windows)

Download **win64-gpl-shared** latest version from https://github.com/BtbN/FFmpeg-Builds/releases

## Installation only for danser
Extract everything (you can skip ffplay) from bin directory to danser's directory like this:
![](https://img.wieku.me/21/2021-10-30_01-48-55_FVzNQ.gif)

## Global installation (because FFmpeg is cool)
1. Create an `FFmpeg` directory in `C:\Program Files\`, so `C:\Program Files\FFmpeg`
2. Extract everything from downloaded archive to the newly created directory so it looks like this:
![](https://img.wieku.me/21/2021-10-30_01-53-54_XdLCi.png)
3. Add `C:\Program Files\FFmpeg\bin` directory to System's Path:
![](https://img.wieku.me/21/2021-10-30_02-02-06_mDCVZ.gif)
4. You need to close the console window (if you had it opened) and open it again, otherwise it won't notice that FFmpeg had been installed.

# How to install (Linux)
Download an `ffmpeg` package using package manager installed on your system, eventually do the same as in [#Installation only for danser](https://github.com/Wieku/danser-go/wiki/FFmpeg#installation-only-for-danser) but download `linux64-gpl-shared` version of FFmpeg
