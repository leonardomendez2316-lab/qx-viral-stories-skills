---
name: hyperframes-rendering
description: Build, validate, preview and render vertical short-form videos with HyperFrames. Use for assembling scenes, audio, captions and final MP4 exports.
---
# HyperFrames Rendering

Use HyperFrames as the editing, composition and rendering stage of QX Viral Stories. It is NOT a 3D character generator or a complete animation engine.

## Requirements
- Check the current HyperFrames documentation and installed CLI before choosing commands.
- HyperFrames requires a compatible Node.js 22+ environment and FFmpeg; verify exact current requirements with its doctor/help output.
- Do not claim a dependency is installed until a command verifies it.
- Do not claim a render succeeded unless the MP4 exists and can be inspected.

## QX delivery target
- Vertical 9:16, 1080x1920, 30 fps.
- MP4 container, H.264 video and AAC audio where supported.
- Spanish dialogue, readable subtitles, balanced dialogue/music, safe margins for mobile UI.
- Aim for ~1:50 unless the episode brief specifies another duration.

## Workflow
1. Inspect project files, media, versions and available commands.
2. Initialize or open the project using the current CLI documentation.
3. Build a scene timeline from approved script and shot list.
4. Add supplied rendered scenes, dialogue, music, sound effects and subtitles.
5. Run lint/validation and fix missing assets, timing, audio and layout issues.
6. Preview the timeline, then render the MP4.
7. Inspect the exported file's duration, dimensions, audio and opening/middle/ending frames.
8. Report exact output path and any remaining issues.

## Asset integrity
- Never substitute blank scenes or generic placeholders while claiming the intended animation is complete.
- If 3D scenes are missing, request or generate them with a separate 3D/image/video tool; explain that HyperFrames only assembles and renders available assets.
- Preserve character appearance, clothing, proportions and locations across shots.
