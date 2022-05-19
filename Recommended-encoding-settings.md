# Hardware encoding
## Nvidia
**Check NVENC compatibility here:** https://en.wikipedia.org/wiki/Nvidia_NVENC

Generally, GTX 9xx or newer cards will have HEVC support while GTX 6xx or newer will have only H264 support

### H264:
```
"Encoder": "h264_nvenc"
"EncoderOptions": "-rc vbr -b:v 400M -cq 22"
"Profile": "high"
"Preset": "p7"
```
### HEVC:
```
"Encoder": "hevc_nvenc"
"EncoderOptions": "-rc vbr -b:v 400M -cq 24"
"Profile": "main"
"Preset": "p7"
```
Faster presets are not worth using, as they offer next to no performance benefits while significantly decreasing encoding efficiency. Sane values for CQ are from 16 to 30, where lower numbers mean higher quality.
If you have a 900 series GPU, you need to use the `slow` preset for HEVC.
Don't change the `-b:v` parameter - 400mbit is the max that can be set and you should increase CQ instead of decreasing the bitrate cap.
## Intel
**Check QuickSync compatibility here:** https://en.wikipedia.org/wiki/Intel_Quick_Sync_Video#Hardware_decoding_and_encoding

Generally, Skylake or newer will have HEVC support while Sandy Bridge or newer will have only H264 support

### H264:
```
"Encoder": "h264_qsv"
"EncoderOptions": "-global_quality 15"
"Profile": "high"
"Preset": "slow"
```
### HEVC:
```
"Encoder": "hevc_qsv"
"EncoderOptions": "-global_quality 20"
"Profile": "main"
"Preset": "slow"
```
Presets `fast` or `medium` are not worth using, as they offer next to no performance benefits while decreasing encoding efficiency. Sane values for `global_quality` are from 5 to 25, where lower numbers mean higher quality.
## AMD
**Check AMF compatibility here:** https://en.wikipedia.org/wiki/Video_Coding_Engine
### H264
```
"Encoder": "h264_amf"
"EncoderOptions": "-qp_i 16 -qp_p 22 -qp_b 22 -quality quality"
"Profile": "high"
"Preset": "0"
```
### HEVC
```
"Encoder": "hevc_amf"
"EncoderOptions": "-qp_i 16 -qp_p 22 -quality quality"
"Profile": "main"
"Preset": "0"
```
QPs are based on x264's default ipratio of 1.4.
If you have a capable CPU you may be better off with software encoding, as AMD's encoder is lacking compared to NVIDIA's or Intel's.
# Software encoding
*It's recommended to only use software encoding if your hardware doesn't support it, or if you have CPU power spare.*
### H264 (default):
```
"Encoder": "libx264"
"EncoderOptions": "-crf 14"
"Profile": "high"
"Preset": "faster"
```
Presets range from ultrafast to placebo. Slowest sane preset is `veryslow`, `ultrafast` preset is only recommended if you need the highest speed possible and don't have any form of hardware encoding. Sane values for CRF are from 8 to 24, where lower numbers mean higher quality.
### HEVC:
```
"Encoder": "libx265"
"EncoderOptions": "-crf 18"
"Profile": "main"
"Preset": "fast"
```
Presets range from ultrafast to placebo. Slowest sane preset is `slow`, if you need `faster` to sustain normal speeds it's better off to use H264 instead. Sane values for CRF are from 10 to 28, where lower numbers mean higher quality.
# Audio
###  AAC (default):
```
"AudioCodec": "aac",
"AudioOptions": "-b:a 320k",
```
AAC is not a very efficient codec, nonetheless it is widely supported and as such is the default. Sane bitrates range from 128k to 320k.
### Opus:
```
"AudioCodec": "libopus",
"AudioOptions": "-b:a 192k",
```
Opus is much more efficient than AAC, however it isn't supported by many editing software and you might need to install a third party video player to play this. Sane bitrates range from 64k to 192k (there is almost no benefit from going over 192k, since beatmap audio and hitsounds are usually not very high quality).