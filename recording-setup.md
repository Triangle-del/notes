# Screen recording setup

## Computer

- Intel Core i3-4005U (2 cores / 4 threads, 1.7 GHz)
- 6 GB RAM
- Intel Haswell integrated graphics
- Linux Mint 22.3, X11
- Display: 1366x768 at 60 Hz
- FFmpeg 6.1.1 installed
- VAAPI H.264 encoding available through `/dev/dri/renderD128`

## Recommendation

Use FFmpeg with VAAPI H.264 for lightweight screen recording. OBS Studio is a better fit for a preview, webcam, or easy audio mixing, but keep it at 720p/30 fps and avoid heavy filters.

## Screen and desktop audio

```bash
ffmpeg -vaapi_device /dev/dri/renderD128 \
  -f x11grab -framerate 30 -video_size 1366x768 -i :0.0 \
  -f pulse -i alsa_output.pci-0000_00_1b.0.analog-stereo.monitor \
  -vf 'format=nv12,hwupload' -c:v h264_vaapi -qp 25 \
  -c:a aac -b:a 128k -movflags +faststart recording.mp4
```

Stop with Ctrl+C. To record the microphone instead of desktop audio, replace the PulseAudio input with:

```text
alsa_input.pci-0000_00_1b.0.analog-stereo
```

## Screen, desktop audio, and microphone

Use the desktop monitor and microphone as separate inputs, then mix them into one audio track:

```bash
ffmpeg -vaapi_device /dev/dri/renderD128 -f x11grab -framerate 30 -video_size 1366x768 -i :0.0 -f pulse -i alsa_output.pci-0000_00_1b.0.analog-stereo.monitor -f pulse -i alsa_input.pci-0000_00_1b.0.analog-stereo -filter_complex '[1:a][2:a]amix=inputs=2:duration=longest:dropout_transition=2[a]' -map 0:v:0 -map '[a]' -vf 'format=nv12,hwupload' -c:v h264_vaapi -qp 25 -c:a aac -b:a 160k -movflags +faststart recording.mp4
```

The monitor source captures computer playback and the input source captures the microphone. Headphones help prevent playback from leaking into the mic. Make a short test recording to check the audio balance.

## Software-encoding fallback

If VAAPI fails to initialize, replace `-vaapi_device ...` and the VAAPI video options with:

```text
-c:v libx264 -preset ultrafast -crf 23
```

Software encoding will use more CPU.
