---
name: vo-cleanup-audio-mix
description: "Use when the user shares or mentions a voiceover or VO, such as \"here's my voiceover\", \"clean up this VO\", \"the VO is too quiet\", \"fix the audio levels\", \"the music is too loud\", \"music too loud\", \"turn the music down\", \"remove pauses\", or \"cut out the dead space\". It shortens long pauses, balances voiceover and music levels, and fades the music out at the end, while keeping the original voiceover untouched."
---

# VO Cleanup & Audio Mix

Cleans raw voiceovers and mixes broadcast-ready audio automatically using pure **FFmpeg**, with zero paid audio plugins or manual DAW work.

## Exact Cleanup & Mix Specs

1. **Untouched Raw Backup:** Always preserve the original raw voiceover file untouched (e.g. copy to `raw_vo_backup.*`) before processing, and let the user listen to the trimmed VO if they want to verify pacing.
2. **Dead-Space Trim to 0.5 Seconds:** Use FFmpeg `silencedetect` to detect long pauses and dead air (typically around `-35dB`) and tighten pauses down to a clean, natural **0.5-second** cap so the pacing stays tight without sounding robotic. Remove leading and trailing dead air.
3. **30 to 50ms Consonant Safety Pad:** Pad every trim boundary by **30 to 50ms** so soft starting consonants (*s, f, th, h*) and word endings are never clipped.
4. **Two-Pass Broadcast Loudness (`loudnorm`):**
   - **Voiceover target:** `-14 LUFS` integrated, true peak `<= -1 dBTP` (limit to `-2.0 dBTP` pre-AAC encode to prevent inter-sample overshoot).
   - **Background music bed:** `-29 LUFS` integrated (exactly **15 LU under** the voiceover so every word punches cleanly on phone speakers).
5. **Music Ending (0.5s Fade-Out):** Whenever music is used, apply an automatic **0.5-second** smooth fade-out on the music track ending on the final frame (`afade=t=out:st=<duration-0.5>:d=0.5`) so the ad never chops abruptly. Do not fade the voiceover.

## Reference FFmpeg Workflow

1. **Detect silences:**
   ```bash
   ffmpeg -i raw_vo.mp3 -af silencedetect=noise=-35dB:d=0.5 -f null -
   ```
2. **Keep speech segments + max 0.5s pause with 30–50ms safety pad** on each cut boundary, and concatenate into `clean_vo.wav`.
3. **Normalize VO to -14 LUFS (two-pass `loudnorm`):**
   ```bash
   ffmpeg -i clean_vo.wav -af loudnorm=I=-14:TP=-2:LRA=7:print_format=json -f null -
   # Pass measured values into second pass to output vo_norm.wav
   ```
4. **Normalize music bed to -29 LUFS and add 0.5s end fade:**
   ```bash
   ffmpeg -i music.mp3 -af "loudnorm=I=-29:TP=-2:LRA=7,afade=t=out:st=<DUR-0.5>:d=0.5" music_bed.wav
   ```
5. **Mix VO + music bed** and verify final MP4 loudness with `ffmpeg -i final.mp4 -af ebur128 -f null -`.

## Pro Tip

Before locking a final delivery render, play the cleaned VO for 5 seconds to make sure the 0.5s pause pacing fits the brand's tone.
