---
name: openverse
description: Find openly licensed sound recordings and ambience for QX Viral Stories through Openverse. Use when a scene needs real footsteps, doors, rain, wind, room tone, city ambience, water, cloth, or other foley and a suitable file is not already available.
---

# Openverse — QX Audio Discovery

## Purpose
Find real audio recordings for QX Viral Stories from openly licensed sources. Openverse is a discovery index for audio and images, not a sound generator or a guarantee that every license statement is correct.

## Search workflow
1. Read the shot list and identify the exact sound needed, its duration, mood, and timestamp.
2. Search Openverse Audio using concrete terms. Try concise English search phrases for broader results (for example: "rain on window", "quiet hallway footsteps", "wooden door close", "night city ambience").
3. Prefer Public Domain or CC0 when a suitable result exists. Other Creative Commons licenses may have conditions such as attribution, share-alike, or non-commercial use; do not assume they are interchangeable.
4. Open the individual result and verify the license, creator, source page, download URL, and any attribution requirements. Openverse warns that it cannot guarantee license metadata accuracy.
5. Save a provenance record beside the downloaded file:
   - title
   - creator
   - original source URL
   - Openverse result URL
   - license name and license URL
   - date accessed
   - required attribution text
6. Download only when the current environment and user permissions allow it. If download or file access is unavailable, provide the result link and provenance rather than claiming the file was obtained.
7. Trim and place the selected sound with the episode's cue sheet. Preserve dialogue and music, and audition the final mix.

## API guidance
Openverse provides a public API for searching audio. Use the current official API documentation before making requests:
https://docs.openverse.org/api/

Do not hardcode credentials, tokens, or secrets in a skill. Respect API usage guidance and do not scrape around access controls.

## QX selection rules
- Search for the actual event, not a vague mood. Match surface/material and environment where possible.
- Prefer clean recordings with minimal background noise and a usable tail.
- Use one ambience bed per location and add only the foley events that matter.
- Never use a recording solely because its title sounds suitable; inspect its preview and metadata.
- Keep a simple asset register so recurring sounds remain consistent across episodes.

## Limits
Openverse does not guarantee that license metadata is accurate. Verify the license on the source page before publication. A Creative Commons license may require attribution or impose other conditions. Never label an asset "free for any use" without checking its exact license.

## Official sources
- Openverse: https://openverse.org/
- About and license scope: https://openverse.org/about
- API documentation: https://docs.openverse.org/api/
