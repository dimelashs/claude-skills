# watch

Vendored copy of the `watch` skill from [bradautomates/claude-video](https://github.com/bradautomates/claude-video) (MIT, Bradley Bonanno), version 0.3.2.

The skill downloads a video, extracts timestamped frames and a transcript, and hands the evidence to the agent. See `skills/watch/SKILL.md` for usage.

## Requirements

Python 3.10+, `ffmpeg` and `yt-dlp` for the local engine. A free Gemini API key is optional. The skill's own setup script handles first-run configuration.

## Provenance

The skill folder is copied unchanged from upstream. The upstream SessionStart setup hook, tests and release workflows are not included. Update by re-copying `skills/watch` from upstream.
