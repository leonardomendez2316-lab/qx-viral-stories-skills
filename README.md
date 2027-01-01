# QX Viral Stories — Production Skills

A tool-agnostic skill library for planning and producing Spanish-language, Roblox-inspired cinematic short stories.

## Skills

| Skill | Purpose |
|---|---|
| [QX Viral Stories Producer](skills/qx-viral-stories-producer/SKILL.md) | Episode planning, story continuity, shot lists and workflow coordination. |
| [HyperFrames](skills/hyperframes/SKILL.md) | Scene composition, dialogue, music, subtitles and MP4 rendering workflow. |
| [Whisper Transcription](skills/whisper-transcription/SKILL.md) | Spanish transcription and timestamped subtitles. |
| [Edge TTS Voice](skills/edge-tts-voice/SKILL.md) | Spanish narration and character dialogue generation. |
| [Geying Character](skills/geying-character/SKILL.md) | Character identity consistency across shots. |
| [Video by Reference](skills/video-by-reference/SKILL.md) | Reference analysis, visual planning and render review. |
| [Earshot](skills/earshot/SKILL.md) | Sound-effect creation and audio analysis instructions. |
| [Real SFX](skills/real-sfx/SKILL.md) | Frame-accurate sound design using recorded audio libraries. |
| [Openverse](skills/openverse/SKILL.md) | Discovery and license-checking workflow for openly licensed audio. |

Audio skill installation notes: [AUDIO-SKILLS-SETUP.md](AUDIO-SKILLS-SETUP.md).

## Default episode target

- Vertical 9:16 video, 1080 × 1920, 30 fps.
- Approximately 1 minute 50 seconds.
- Spanish dialogue and readable subtitles.
- Consistent character designs, voices, locations and props.
- Final MP4 must be rendered and inspected before it is described as complete.

## Important tool boundaries

A skill supplies instructions; it does not install external dependencies or guarantee tool access. Earshot requires its local package or MCP server. Real SFX requires its complete upstream skill folder, scripts, Python, FFmpeg and a configured sound library. Openverse is a search/discovery service, not a sound generator. Verify exact asset licenses and attribution requirements before publication.

Check the actual environment before production. Never claim that software is installed, audio was auditioned, an asset was downloaded, or an MP4 was rendered unless verified. Prefer free workflows and do not activate billing or paid services without explicit approval.

## Using this repository with Claude

Import the skill folders through Claude's skill upload flow. If Claude requires a ZIP, package each skill folder separately with its SKILL.md and any supporting files. The GitHub repository itself is a source library, not an automatic installation.

## Repository layout

- skills/ — individual skill folders
- AUDIO-SKILLS-SETUP.md — audio skill setup and limitations
- GEMINI-NEW-EPISODE-SETUP.md — episode setup notes for Gemini
