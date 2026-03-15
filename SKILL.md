---
name: ffmpeg
version: 1.0.0
description: "FFmpeg — Audio/video conversion, streaming, and manipulation."
metadata:
  workspace: site
  extensionKind: behavior
  openclaw:
    category: media
    requires:
      bins:
        - ffmpeg
        - ffprobe
    install:
      - kind: brew
        formula: ffmpeg
        label: Install FFmpeg (macOS)
      - kind: download
        url: https://ffmpeg.org/download.html
        label: Download FFmpeg
  agent:
    triggers:
      - "ffmpeg"
      - "video conversion"
      - "audio conversion"
      - "video processing"
      - "extract audio"
---

# FFmpeg

FFmpeg is a powerful multimedia framework for handling audio and video.

## Installation

```bash
# macOS
brew install ffmpeg

# Linux
sudo apt install ffmpeg

# Windows
# Download from https://ffmpeg.org/download.html
```

## Basic Commands

### Video Conversion

```bash
# Convert video to MP4
ffmpeg -i input.avi output.mp4

# Convert to H.264
ffmpeg -i input.mov -c:v libx264 output.mp4

# Convert to WebM (VP9)
ffmpeg -i input.mp4 -c:v libvpx-vp9 output.webm
```

### Audio Extraction

```bash
# Extract audio from video
ffmpeg -i input.mp4 -vn -acodec libmp3lame output.mp3

# Extract as WAV
ffmpeg -i input.mp4 -vn -acodec pcm_s16le output.wav

# Extract AAC
ffmpeg -i input.mp4 -vn -acodec aac output.aac
```

### Audio Conversion

```bash
# Convert MP3 to WAV
ffmpeg -i input.mp3 output.wav

# Convert to AAC
ffmpeg -i input.flac -acodec aac output.m4a

# Change bitrate
ffmpeg -i input.mp3 -b:a 192k output.mp3
```

### Video Info

```bash
# Get video info
ffprobe -v quiet -print_format json -show_format -show_streams input.mp4

# Get duration
ffprobe -v error -show_entries format=duration -of default=noprint_wrappers=1:nokey=1 input.mp4
```

### Streaming

```bash
# Stream to RTMP server
ffmpeg -re -i input.mp4 -c:v libx264 -preset veryfast -f flv rtmp://server/live/stream

# Screen recording
ffmpeg -f avfoundation -i "1:0" -c:v libx264 -preset fast -c:a aac output.mkv
```

## Common Options

| Flag | Description |
|------|-------------|
| `-i` | Input file |
| `-c:v` | Video codec |
| `-c:a` | Audio codec |
| `-b:a` | Audio bitrate |
| `-b:v` | Video bitrate |
| `-r` | Frame rate |
| `-s` | Resolution |
| `-ss` | Seek position |
| `-t` | Duration |
| `-y` | Overwrite output |
| `-progress` | Progress output |

## Tips

- Use `-progress` to track encoding progress
- Use `-hwaccel auto` for hardware acceleration
- Use `-threads` for parallel encoding
