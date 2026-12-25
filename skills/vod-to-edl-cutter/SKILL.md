---
name: vod-to-edl-cutter
description: Turn multi-hour stream transcripts (whisper-server) or timestamp notes into a timecoded Edit Decision List (EDL) for long-form YouTube videos and spin-off Shorts.
---
# VOD-to-EDL Story Cutter
1. Read the raw transcript or stream log note before proposing cuts.
2. Output a Markdown Edit Decision List table with columns: `Act / Chapter`, `Timecode In-Out`, `Action (KEEP / CUT / SPEED-UP 4x)`, `Story Beat & Visual Cue (Zoom / Map / B-Roll)`, and `Shorts Spin-Off Potential`.
3. Flag dead air, menu/stash sorting, and repetitive backtracking for `CUT` or `SPEED-UP 4x` unless comedic banter carries the scene.
4. Save the completed EDL to `02-Projects/Streaming-Content/Long-Form/` and remind the user to tap **Sync-Vault**.
