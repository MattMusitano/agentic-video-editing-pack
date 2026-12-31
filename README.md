# Agentic Video Editing Pack — 6 Principal Creator Skills

Six modular, brand-neutral video editing skills built for agentic video editing with HyperFrames, FFmpeg, and your AI coding agent (Grok Bot, Claude Code, or ChatGPT Codex).

## Included Skills

1. **`master-agentic-video-edit`** — Core orchestrator: intake defaults (captions on, Classic captions, Classic White hook, asks every time), visual-to-script matching, 5-second pacing cap, 15% safe zones, face protection, shot-cut caption timing, broadcast audio targets, export specs, and automatic Pre-Export QC.
2. **`text-on-screen-hook-presets`** — Curiosity-driven and ICP call-out 4 to 10 word opening hooks. Includes the self-contained **Classic White** preset (with bundled `PlusJakartaSans.ttf`) plus self-learning **Other** mode that clones any reference and auto-saves it.
3. **`caption-presets`** — Phrase-timed, shot-cut-safe captions using `npx hyperframes transcribe`. Includes the built-in **Classic** preset (with bundled `Montserrat.ttf`) plus self-learning **Other** mode that clones any reference and auto-saves it.
4. **`watch-video`** — Extracts timestamped visual frames and transcripts from raw clips or URLs so your agent watches footage before cutting, mapping faces, motion, and any existing text or watermarks.
5. **`vo-cleanup-audio-mix`** — Pure-FFmpeg voiceover dead-space trimming (0.5s cap + 30–50ms safety pad), untouched raw backup, broadcast loudness (`-14 LUFS` VO / `-29 LUFS` music bed, `<= -1 dBTP`), and automatic 0.5s music fade-out.
6. **`pre-export-qc-checklist`** — Automated 12-point Pre-Export QC gate run automatically before every export.

## One-Line Install (Claude Code, Codex, and Grok Bot)

Install the open-source HyperFrames engine and all 6 Principal Creator skills in one go:

```bash
npx skills add heygen-com/hyperframes && npx skills add MattMusitano/agentic-video-editing-pack
```

Repository: https://github.com/MattMusitano/agentic-video-editing-pack

## Bundled Helper Assets

- `skills/text-on-screen-hook-presets/assets/fonts/PlusJakartaSans.ttf`
- `skills/text-on-screen-hook-presets/presets/classic_white_hook.css`
- `skills/caption-presets/assets/fonts/Montserrat.ttf`
- `skills/watch-video/scripts/` (`watch.py`, `frames.py`, `download.py`, `transcribe.py`, `whisper.py`, `config.py`, `setup.py`)
