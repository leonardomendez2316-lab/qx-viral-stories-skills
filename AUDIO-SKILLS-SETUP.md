# QX Viral Stories — Audio Skills

This repository now includes three audio-focused Claude skills:

- [Earshot](skills/earshot/SKILL.md) — sound generation and audio analysis instructions. The actual Earshot tool is a local Python package / MCP server.
- [Real SFX](skills/real-sfx/SKILL.md) — frame-accurate sound-design workflow. The full upstream folder and scripts are required for actual processing.
- [Openverse](skills/openverse/SKILL.md) — discovery and license-verification workflow for openly licensed audio.

## Important distinction

A Claude skill supplies instructions and workflow knowledge. It does not automatically install external software, grant terminal access, provide FFmpeg, download sound libraries, or render a video.

For Claude.ai skill upload, package each skill folder with its SKILL.md and any required supporting files. For actual Earshot / Real SFX execution, use an environment that supports Python, FFmpeg, local files, and (for Earshot MCP) a running MCP server.

## Upstream projects

- Earshot: https://github.com/Leonxlnx/earshot
- Real SFX: https://github.com/Clipwing/skills/tree/main/skills/real-sfx
- Openverse: https://openverse.org/ and https://docs.openverse.org/api/

## Licensing

Do not redistribute upstream scripts or sound packs without checking their licenses. For every Openverse asset, retain creator, source URL, exact license, license URL, and attribution requirements. Verify the license at the original source before publishing.
