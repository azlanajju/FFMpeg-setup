# 🎥 FFmpeg HLS Adaptive Streaming Setup

This project demonstrates how to use **FFmpeg** to create HLS (HTTP Live Streaming) video chunks at multiple resolutions — **360p**, **480p**, and **720p** — for adaptive bitrate streaming.

---

## 📦 Prerequisites
- [FFmpeg](https://ffmpeg.org/download.html) installed and added to PATH  
- A source video file named `input.mp4`
- Basic command-line or PowerShell access

---

## 🧩 Folder Structure

After running the commands, your folder will look like this:

ffmpeg/
├── input.mp4
├── 360p/
│ ├── segment_000.ts
│ ├── segment_001.ts
│ └── playlist.m3u8
├── 480p/
│ ├── segment_000.ts
│ ├── segment_001.ts
│ └── playlist.m3u8
├── 720p/
│ ├── segment_000.ts
│ ├── segment_001.ts
│ └── playlist.m3u8
└── master.m3u8


---

## ⚙️ Commands

### 🟢 360p

ffmpeg -i input.mp4 -vf scale=-2:360 -c:a aac -ar 48000 -b:a 96k -c:v h264 -profile:v main -crf 20 -g 48 -sc_threshold 0 -b:v 800k -maxrate 856k -bufsize 1200k -hls_time 6 -hls_playlist_type vod -hls_segment_filename "360p/segment_%03d.ts" 360p/playlist.m3u8

480p
ffmpeg -i input.mp4 -vf scale=-2:480 -c:a aac -ar 48000 -b:a 128k -c:v h264 -profile:v main -crf 20 -g 48 -sc_threshold 0 -b:v 1400k -maxrate 1498k -bufsize 2100k -hls_time 6 -hls_playlist_type vod -hls_segment_filename "480p/segment_%03d.ts" 480p/playlist.m3u8

720p
ffmpeg -i input.mp4 -vf scale=-2:720 -c:a aac -ar 48000 -b:a 128k -c:v h264 -profile:v main -crf 20 -g 48 -sc_threshold 0 -b:v 2800k -maxrate 2996k -bufsize 4200k -hls_time 6 -hls_playlist_type vod -hls_segment_filename "720p/segment_%03d.ts" 720p/playlist.m3u8

One-Shot Command (All Resolutions + Master Playlist)

##Run this single command to generate 360p, 480p, and 720p segments automatically, along with a master.m3u8 playlist:

ffmpeg -i input.mp4 `
-map 0:v -map 0:a -c:v h264 -c:a aac -ar 48000 -b:a 128k `
-var_stream_map "v:0,a:0 v:0,a:0 v:0,a:0" `
-filter:v:0 scale=-2:360 -b:v:0 800k -maxrate:v:0 856k -bufsize:v:0 1200k `
-filter:v:1 scale=-2:480 -b:v:1 1400k -maxrate:v:1 1498k -bufsize:v:1 2100k `
-filter:v:2 scale=-2:720 -b:v:2 2800k -maxrate:v:2 2996k -bufsize:v:2 4200k `
-f hls -hls_time 6 -hls_playlist_type vod `
-hls_segment_filename "v%v/segment_%03d.ts" `
-master_pl_name master.m3u8 "v%v/playlist.m3u8"


Master Playlist (Manual)
#EXTM3U
#EXT-X-VERSION:3

#EXT-X-STREAM-INF:BANDWIDTH=800000,RESOLUTION=640x360
360p/playlist.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=1400000,RESOLUTION=854x480
480p/playlist.m3u8
#EXT-X-STREAM-INF:BANDWIDTH=2800000,RESOLUTION=1280x720
720p/playlist.m3u8
