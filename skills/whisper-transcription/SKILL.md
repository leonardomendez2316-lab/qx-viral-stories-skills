---
name: whisper-spanish-transcription
description: Transcribe Spanish dialogue and create timestamped subtitle files with OpenAI Whisper.
---
# Whisper Spanish Transcription

Use Whisper to create draft transcripts and timestamped subtitles from supplied audio or video.

## Setup
- Verify Python and FFmpeg are available.
- In a compatible environment, install with: python -m pip install -U openai-whisper
- The first model run may need an internet connection to download model files.
- Never state installation or transcription succeeded without checking the command result and output files.

## Workflow
1. Identify the exact source audio/video and preserve the original.
2. Transcribe in Spanish; choose a model appropriate to available compute.
3. Export SRT or VTT with timestamps.
4. Review punctuation, speaker changes, names and Panamanian slang manually.
5. Keep subtitle lines short and readable on a 9:16 screen.
6. Return the transcript and exact subtitle file path.

## Accuracy
Whisper output is a draft. Do not invent unclear words; mark uncertain audio for review. Do not silently translate Spanish dialogue into another language.
