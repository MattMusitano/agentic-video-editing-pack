---
name: master-agentic-video-edit
description: "Use when the user asks for any video edit, such as \"edit this ad\", \"edit this video\", \"make a video\", \"cut this\", \"remake this\", \"revision\", \"can you revise this\", or \"change v2\", or when they share a voiceover and footage and say \"here's my voiceover and footage, turn this into an ad\". Load first as the main editing skill: it guides the full edit in HyperFrames, calls on the supporting skills automatically, and runs a quality check before export."
---

# Master Agentic Video Edit

Load this skill first on every video edit. It orchestrates the full workflow from raw footage and voiceover to a finished, QC-verified 9:16 MP4 rendered with HyperFrames.

## Smart Intake Defaults

- **Captions ON by default:** Captions are on by default and use the **Classic** caption preset, unless the user asks otherwise.
- **Text hook defaults to Classic White:** The default text-on-screen hook style is **Classic White**, unless the user asks otherwise.
- **Asks every time:** Even with these defaults, ask the user before rendering which caption style and which text hook style to use. The options are the built-in **Classic** captions or **Classic White** text hook, or **Other**, where the user shares their own reference screenshot or video (which is recreated and auto-saved as a new preset).

## Workflow Order

1. **Inspect footage first (`watch-video`):** Watch every raw B-roll clip before cutting so you know what is on screen, where faces and key subjects sit, and whether any clip has burned-in text or watermarks.
2. **Clean voiceover and mix audio (`vo-cleanup-audio-mix`):** Keep an untouched backup of the raw voiceover, trim dead space to a 0.5-second cap with a 30 to 50ms consonant safety pad, and mix to broadcast loudness targets.
3. **Plan shots against the script:** Write a 1-line visual meaning plan per shot before assembling the timeline.
4. **Confirm styles:** Ask the user for their caption style (**Classic** or **Other**) and text-on-screen hook style (**Classic White** or **Other**), using the defaults if they confirm.
5. **Apply hook and captions (`text-on-screen-hook-presets`, `caption-presets`):** Build editable HTML/CSS/GSAP overlays in HyperFrames using word-level timestamps from `npx hyperframes transcribe`.
6. **Run Pre-Export QC (`pre-export-qc-checklist`):** Run the full Pre-Export QC Checklist automatically before every export and fix any failure before delivering.

## Core Editing Rules

1. **Visuals Match Script (The Mute Test):** Before cutting, write a 1-line visual meaning plan per shot. If you watch the ad on mute, the footage alone must still tell the story, literal noun first, zero generic filler.
2. **Motion on Frame 0 & 5-Second Pacing Cap:** Frame 0 starts mid-motion (never a dead static stare), and no visual sits for more than **5 seconds** without a cut, zoom, angle change, or graphic shift.
3. **Strict 15% Safe Zones & Face Protection:** Zero captions, hooks, or graphics in the top 15% (`y < 288px`) or bottom 15% (`y > 1632px`) on a 1080x1920 canvas, and never cover a speaker's face.
4. **Shot-Cut Caption Timing:** Captions appear on the first spoken word, never show a word before the shot where it is spoken, and never bleed across a shot cut.
5. **Broadcast Audio Target:** Voiceover normalized to **-14 LUFS**, music bed mixed 15 LU under at **-29 LUFS**, true peak capped at **-1 dBTP**.
6. **Never Over Faces or Key Subjects:** No caption, text hook, badge, logo, or other graphic ever covers a face (eyes and the front of the face or muzzle, people or animals) or a key subject such as the product or a product label. The back or side of a head is fine. If something overlaps, move or shrink it while keeping it inside the safe zone, or change the shot.
7. **B-roll Relevance:** Every shot shows what its line says, with the literal noun or action first and no generic filler or props the words do not mention. The mood of the shot matches the line, and the footage is the right product or service category.
8. **B-roll Variety and Continuity:** Do not repeat the same clip or angle back to back. Keep one consistent subject (the same person, animal, or product) through the cut.
9. **Clean Picture:** No black frames, frozen frames, black edges, or watermarks anywhere in the video.
10. **Export Specs:** Export 9:16 at 1080x1920 and 30 fps, full quality (H.264, yuv420p, `-movflags +faststart`, AAC stereo), with no watermark.
11. **Pre-Export QC:** Before every export, run the **Pre-Export QC Checklist Skill** (`pre-export-qc-checklist`) automatically and fix anything that fails before delivering.

## macOS vs Linux Emoji Note

If you run on **macOS**, Chromium renders native Apple Color Emoji automatically. If you run on **Linux**, Chromium defaults to Noto Color Emoji unless Apple emoji PNGs are supplied. Flag this whenever an emoji is used in a hook or caption.
