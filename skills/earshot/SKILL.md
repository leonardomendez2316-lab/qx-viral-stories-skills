---
name: earshot
description: Create and evaluate sound effects for QX Viral Stories using the Earshot audio tool. Use for Roblox-cinematic ambience, footsteps, doors, cloth, water, interface cues, transitions, and short effects; also use to inspect, compare, trim, and measure supplied audio. Do not claim to have heard audio unless an actual listening-capable tool returned a listening result.
---

# Earshot — QX Viral Stories

## Purpose
Create purposeful sound effects and ambience for Spanish-language Roblox-cinematic episodes. Prioritize clear storytelling, believable environments, restrained layering, and dialogue intelligibility.

## When to use
- A scene needs a specific foley sound or environmental ambience.
- A transition needs a short designed cue.
- A supplied sound needs measurement, trimming, comparison, or a timeline review.
- A scene has no suitable recording and a generated sound is acceptable.

## Workflow
1. Read the episode continuity notes and shot list. Identify the exact visual event and timestamp that needs sound.
2. Prefer a real recording when the scene depicts a recognizable real-world action. Use generated designs only when no suitable recording exists or when a stylized cue is intended.
3. If the Earshot command or MCP server is available, use its documented tools. Typical local setup is Python 3.10+ and the package installed from the official GitHub repository:
   `pip install "earshot @ git+https://github.com/Leonxlnx/earshot"`
   FFmpeg is needed for reading video and for formats such as MP3/OGG/WebM; WAV can be written without it.
4. Make one sound or one coherent sound set, save outputs in the episode's working directory, and record the chosen design, duration, peak, loudness, and cleanliness result.
5. If Earshot reports that it does not have the requested sound, never label a nearest substitute as the real thing. Either build from documented parts, search a licensed recording with Openverse, or leave the moment quiet.
6. Keep sounds short and purposeful. Avoid filling every movement with noise.
7. Check the finished mix with a human listen before publication.

## QX mix rules
- Dialogue is the priority. Lower or omit effects under important dialogue.
- Keep music and ambience below speech; avoid stacking multiple impacts or whooshes on one cut.
- Use consistent ambience within the same location and episode.
- Match each cue to the action shown; do not add sounds for events that are not visible or implied.
- Save a cue log with timestamp, visual event, sound filename/source, and license/provenance.
- Do not invent tool results. If Earshot is unavailable in the current Claude environment, state that the skill provides instructions but cannot execute the local package here.

## Useful commands (only when a Python/terminal environment is actually available)
- `earshot doctor`
- `earshot make "soft footsteps on a tiled hallway" -o work/sfx/footsteps.wav`
- `earshot sounds --search "rain on window"`
- `earshot find input.wav "a single clean door close" --top 3`

## Limits and safety
Earshot is a local Python tool, not a hosted Claude feature. Its optional listening models require a substantial first download; do not download them unless the environment has sufficient storage and the user approves. Do not say a sound was auditioned based only on numeric analysis.

## Official source
- Skill and implementation: https://github.com/Leonxlnx/earshot
- Skill file: https://github.com/Leonxlnx/earshot/tree/main/skills/earshot
