---
name: real-sfx
description: Add frame-accurate sound design to QX Viral Stories videos using real recorded effects from an available sound library. Use when adding foley, ambience, transitions, or timed effects while preserving narration, dialogue, and music.
---

# Real SFX — QX Viral Stories

## Purpose
Sound-design a rendered episode using real recordings rather than generic synthesized effects. Place cues against the actual picture and preserve the original dialogue and music.

## Required inputs
- The current rendered MP4.
- Episode shot list or cue sheet, if available.
- A sound library with documented provenance, or a small CC0 interface pack.
- A working environment with Python 3.9+ and FFmpeg/ffprobe.
- The complete upstream Real SFX skill folder and its scripts. This SKILL.md alone is not the renderer.

## Workflow
1. Inspect the episode and continuity notes. Build a cue list with exact timestamps, visible event, intended sound, and whether dialogue is present.
2. Run the upstream setup check before editing. If scripts, FFmpeg, libraries, or dependencies are missing, report the blocker; do not pretend the render was processed.
3. Prefer the project's own cue list or event data. If absent, inspect the video frames and draft candidate cues for human review.
4. Use real recordings from the configured sound library. Use a CC0 UI pack only for interface moments, not as a substitute for physical foley.
5. Keep original voice and music. Use voice-safe mixing/ducking when available. Do not double a synthesized layer already baked into the source video.
6. Place each effect at the event's actual frame. If no suitable recording exists, leave the moment quiet and list it in the report rather than forcing a mismatched sound.
7. Render a new MP4 and a separate SFX WAV track. Preserve the source render unchanged.
8. Produce a cue report listing timestamp, cue, source filename, processing, and any uncertainty. Run the upstream critique/level checks.
9. A human must listen to the result before publication; do not claim to hear it unless the audio was actually played and reviewed.

## QX storytelling rules
- Dialogue and emotional beats take priority over effects.
- Keep the same ambience across shots in one location unless the story changes location.
- Use effects to reinforce visible actions and story reveals, not to decorate every camera movement.
- Keep transitions restrained; reserve stronger cues for meaningful reveals.
- Maintain continuity of recurring props and locations.
- Never replace or rewrite the spoken dialogue during sound design.

## Installation and availability
The full upstream implementation is maintained at https://github.com/Clipwing/skills/tree/main/skills/real-sfx. It requires the complete skill directory, including scripts and references, plus Python and FFmpeg. Install/import the full folder when supported; copying this single SKILL.md does not provide the processing scripts.

Claude's ability to upload a skill does not itself provide a terminal, Python, FFmpeg, or filesystem access. If those tools are unavailable, use this skill as a planning/checklist guide and do not claim an MP4 was rendered.

## License and source
- Upstream skill: https://github.com/Clipwing/skills
- Skill source: https://github.com/Clipwing/skills/tree/main/skills/real-sfx
- Check upstream LICENSE and bundled asset licenses before redistributing the complete skill or its sound pack.
