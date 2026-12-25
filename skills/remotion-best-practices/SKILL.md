---
name: remotion-best-practices
description: Build React/TypeScript Remotion compositions, animated OBS widgets, and 9:16 vertical gaming Shorts videos with clean frame-driven animations.
---

# Remotion Best Practices

## Rules

1. **Frame-driven animation only.** Use `useCurrentFrame()` and `useVideoConfig()` for all animations — never CSS transitions or `requestAnimationFrame`.

2. **Scene timing.** Use `<Sequence>` and `<Series>` for scene structure, and `interpolate()` with `extrapolateLeft: 'clamp'` and `extrapolateRight: 'clamp'` so values never overshoot outside their range.

3. **Output formats.**
   - Vertical Shorts (E:\Video Clips): 1080x1920 at 30 or 60 fps.
   - OBS browser overlays: transparent backgrounds (`rgba(0,0,0,0)`).

4. **Assets.** Keep all assets in `public/` and reference them with `staticFile()`.

5. **Git safety.** Never run git commands inside `/storage/emulated/0`. Remind the user to tap the Sync-Vault widget when finished.
