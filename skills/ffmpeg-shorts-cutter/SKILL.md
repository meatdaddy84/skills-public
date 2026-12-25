---
name: ffmpeg-shorts-cutter
description: Generate exact FFmpeg commands for 9:16 vertical gaming Shorts, facecam split-screen crops, -14 LUFS loudness normalization, and Whisper .srt subtitle burn-in.
---
# FFmpeg Gaming Shorts Cutter
1. Target `1080x1920` (60 fps, `libx264`, `-crf 18`, `-preset fast`, `aac` 192k) for files in `E:\Video Clips`.
2. When building split-screen gaming Shorts, crop gameplay to `1080x1280` (bottom) and facecam to `1080x640` (top) using `vstack`.
3. Include `loudnorm=I=-14:TP=-1.5:LRA=11` on game/mic audio and style `.srt` captions inside the safe middle zone (`MarginV=420`).
4. Never execute heavy video renders on the Pixel; output ready-to-run PowerShell/FFmpeg commands and save them to `02-Projects/Streaming-Content/`.
