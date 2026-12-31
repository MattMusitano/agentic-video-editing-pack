---
name: pre-export-qc-checklist
description: "Use when a video is about to be exported or finally rendered (run this automatically every time), or when the user asks to \"check the cut\", \"QC\", \"run QC\", \"check this video before I export\", or \"is this ready to export?\". It runs a quality check on the video and returns a pass or fix list covering visuals, text placement, captions, audio levels, and the exported file."
---

# Pre-Export QC Checklist

Runs automatically before every export when using **Master Agentic Video Edit** (`master-agentic-video-edit`). Uses built-in HyperFrames + FFmpeg commands and visual frame inspection to output a crisp **PASS / FIX** checklist before delivery. Fix any failed item before handing off the final video.

## The Automated QC Checklist

1. **HyperFrames Timeline & Snapshot Check:** Run `npx hyperframes check --snapshots` to lint the HTML/CSS timeline, verify every asset loads cleanly, and output annotated overview frames.
2. **Technical Spec Verification (`ffprobe`):** Confirm the correct aspect ratio (9:16 vertical unless briefed otherwise), exact **1080x1920** resolution, expected FPS (30 fps), length matching the voiceover and `data-duration`, and a valid AAC stereo audio stream.
3. **Loudness Audit (`ffmpeg ebur128` / `loudnorm`):** Read the rendered MP4 to verify integrated loudness sits right around **-14 LUFS** with true peak **<= -1 dBTP**, the voice is clearly above any music, any music bed sits about 15 LU under the voiceover (`-29 LUFS`), and there is no clipping or distortion.
4. **Visual Frame-Grab Inspection:** Grab frames at **0.1s** (hook on), the **hook-off cut**, and key **caption transitions**, plus a contact sheet across the whole video. Visually inspect each frame for:
   - Top & bottom **15% safe-zone** compliance (`y >= 288px` and `y <= 1632px` on 1080x1920)
   - Zero text, captions, or graphics covering faces or key subjects (such as the product or product label)
   - Clean font & emoji rendering
   - Zero blank, black, or half-loaded frames
5. **Caption Sync and Spelling:** Cross-check the rendered caption chunks against the spoken script for spelling accuracy, offer accuracy, and the Phrase Rule. Confirm each caption appears on its first spoken word and never crosses a shot cut.
6. **Visuals Match Script, Line by Line:** Check every shot against its script line with the mute test: the footage shows what the line says, the mood matches, and nothing contradicts the words.
7. **Pacing:** Confirm no visual sits for more than **5 seconds** without a cut, zoom, angle change, or graphic shift, and the opening is moving on frame 0.
8. **Hook Check:** Confirm the text-on-screen hook is on at frame 0, readable in one glance (4 to 10 words), clear of faces, and hard off on a cut between 3s and 6s.
9. **Dead Space:** Confirm long pauses in the voiceover are trimmed, with no clipped word starts or endings, and no dead silence at the start or end.
10. **B-roll Cleanliness:** Confirm no burnt-in third-party text, captions, logos, or watermarks in the B-roll, and no watermark anywhere in the video, including all four corners of every shot.
11. **End Card or CTA:** If an end card or CTA is used, confirm it shows the approved copy, is spelled correctly, sits inside the safe zones, and stays on screen long enough to read.
12. **Final File Check:** Verify the exported MP4 plays and decodes cleanly from start to end (`ffmpeg -v error -i final.mp4 -f null -`), with no missing assets, broken fonts, or audio dropouts.

## Output Format

Report a short **PASS / FIX** summary covering every item above before delivering the video. If any item is marked **FIX**, resolve it and re-run the affected check before final handoff.
