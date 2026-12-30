# QX Viral Stories — Production Skills

A small, tool-agnostic skill library for planning and producing Spanish-language, Roblox-inspired cinematic short stories.

## What is included

| Skill | File | Purpose |
|---|---|---|
| QX Viral Stories Producer | [skills/qx-viral-stories-producer/SKILL.md](skills/qx-viral-stories-producer/SKILL.md) | Plans the episode, story, continuity, shot list and end-to-end workflow. |
| HyperFrames Rendering | [skills/hyperframes/SKILL.md](skills/hyperframes/SKILL.md) | Assembles scenes, dialogue, music and subtitles, then validates and renders MP4. |
| Whisper Transcription | [skills/whisper-transcription/SKILL.md](skills/whisper-transcription/SKILL.md) | Creates Spanish transcripts and timestamped subtitles from supplied audio/video. |
| Edge TTS Voice | [skills/edge-tts-voice/SKILL.md](skills/edge-tts-voice/SKILL.md) | Generates Spanish narration and character dialogue with edge-tts. |
| Geying Character | [skills/geying-character/SKILL.md](skills/geying-character/SKILL.md) | Locks character identity and checks visual drift across shots. |
| Video by Reference | [skills/video-by-reference/SKILL.md](skills/video-by-reference/SKILL.md) | Analyzes references, plans visual style and motion, and reviews renders. |

## Default episode target

- Vertical 9:16 video, 1080 × 1920, 30 fps.
- Approximately 1 minute 50 seconds.
- Spanish dialogue and readable subtitles.
- Consistent character designs, voices, locations and props.
- Final MP4 must be rendered and inspected before it is described as complete.

## Important tool boundaries

- The Producer skill coordinates the workflow; it does not itself generate video.
- HyperFrames is an editing/composition/rendering stage. It is not a 3D character or animation generator.
- Whisper transcribes supplied audio/video; it does not create dialogue.
- Edge TTS creates speech audio; it does not create video.
- Node.js 22+, FFmpeg, Python, internet access, model downloads and external services must be checked in the actual environment. Never assume they are installed or available.
- Prefer free workflows. Do not activate billing or paid services without explicit approval.
- Never claim that an asset, installation, transcription or MP4 exists until its output has been verified.

## How to use this repository with an AI assistant

1. Read this README first.
2. Read all four SKILL.md files linked above.
3. Treat each file as workflow instructions, not as proof that the listed tools are installed.
4. Before production, report which tools are actually available in the current environment.
5. If the assistant cannot import GitHub repositories, provide the relevant SKILL.md contents directly in the chat or attach a repository archive through a supported file-upload feature.

## Suggested first prompt

"Read this repository's README and all four SKILL.md files. Summarize the role and limitations of each skill. Then inspect the tools available in your current environment and propose a free, realistic production workflow for a 9:16 Spanish-language episode of about 1:50. Do not claim that software is installed or that a video has rendered unless you verify it. Identify blockers before starting."

## Repository layout

- README.md
- skills/edge-tts-voice/SKILL.md
- skills/hyperframes/SKILL.md
- skills/qx-viral-stories-producer/SKILL.md
- skills/whisper-transcription/SKILL.md
- skills/geying-character/SKILL.md
- skills/video-by-reference/SKILL.md
- skills/video-by-reference/SUPPORTING-RESOURCES.md (bundled guides and helper scripts)
- GEMINI-NEW-EPISODE-SETUP.md
