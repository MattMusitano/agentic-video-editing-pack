---
name: caption-presets
description: "Use when the user mentions captions or subtitles, such as \"add captions\", \"add subtitles\", \"fix the captions\", \"make captions like this\" (with a reference screenshot or video), \"new caption style\", or \"change the caption style\". It generates video captions synced to speech in HyperFrames, using the Classic style or a new preset copied from a reference and saved for next time."
---

# Caption Presets

Generates native-looking, phrase-timed video captions in HyperFrames using built-in `npx hyperframes transcribe` (zero messy local Python setup), strict shot-cut boundaries, and editable HTML chunks.

This skill is **self-learning**: buyers start with one built-in style (**Classic**), and any reference they share under **Other** becomes a new saved preset inside the skill for next time.

## Always Ask Before Rendering

Even though **Classic** is the default, ask the user on every edit which caption style they want:
1. **Classic** (built-in default)
2. **Other: Share Your Own Reference** (auto-saves to your skill)
(Plus any custom presets the user has previously saved.)

## Caption Timing & Phrase Rules

- **Built-in word timestamps:** Use `npx hyperframes transcribe` first (with OpenAI Whisper API or `whisper.cpp` as optional fallbacks).
- **The Phrase Rule:** Split captions on natural spoken phrases and pauses `> 0.30s`. Keep the last word of a phrase with its own phrase, and never leave a lonely orphan word on a new line.
- **Strict Shot-Cut Boundary:** Each caption appears on its first spoken word (never more than 40ms early or 2 frames late), never shows a word before the shot where it is spoken, and never bleeds across a shot cut.
- **Editable HTML chunks:** Render every caption chunk as its own clean `<div>` on a captions track so spelling or timing can be tweaked in seconds.
- **Safe zone & face protection:** Keep captions inside the 15% top/bottom safe zones (`y >= 288px` and `y <= 1632px` on 1080x1920) and never cover a front face or key subject.

## Built-In Preset: Classic (Default)

- **Look (1080x1920; scale proportionally for other sizes):**
  - Font: **Montserrat SemiBold (600)**, bundled at `assets/fonts/Montserrat.ttf`
  - Size: `46px`, `line-height: 1.0`
  - Colour: white `#FFFFFF` fill
  - Outline: `5px` black stroke behind fill (`-webkit-text-stroke: 5px #000; paint-order: stroke fill;`)
  - Shadow: `text-shadow: 0 0 3px rgba(0,0,0,0.85), 0 2px 4px rgba(0,0,0,0.5);`
  - No background box, no highlight colour, no animation (hard on, hard off)
- **Position & width:** `left: 90px; top: 1340px; width: 900px;` (83% of frame width, centred, sitting at ~70% down the frame, above the bottom 15% safe zone). Fixed position for every chunk.
- **Chunking:** **20-char / 2-line max** per caption. Use manual line breaks (`white-space: pre-line`), about 3 to 5 words per line. Short phrases sit cleanly on 1 line.

```css
@font-face {
  font-family: "Montserrat";
  src: url("assets/fonts/Montserrat.ttf") format("truetype");
  font-weight: 100 900;
}
.caption {
  position: absolute; left: 90px; top: 1340px; width: 900px; height: auto; z-index: 9;
  text-align: center; white-space: pre-line;
  font-family: "Montserrat", sans-serif; font-weight: 600; font-size: 46px; line-height: 1.0;
  color: #fff; -webkit-text-stroke: 5px #000; paint-order: stroke fill;
  text-shadow: 0 0 3px rgba(0,0,0,0.85), 0 2px 4px rgba(0,0,0,0.5);
}
```

```html
<div id="caption-01" class="clip caption" data-track-kind="captions" data-start="0.0000" data-duration="2.1000" data-track-index="2">your first caption line
second line here</div>
```

## Option 2: Other — Share Your Own Reference (Auto-Saves to Your Skill)

When the user picks **Other**:
1. Ask them to drop in a **screenshot or reference video** showing a caption style they love.
2. Inspect the font weight, case, outline/shadow, highlight colour, pill/box style, line length, and screen position (using the **Watch Video Skill** for video references).
3. Build the exact CSS preset and apply it to the current edit.
4. **Automatically save that new style** into the personal preset bank inside this skill (as a new `## Saved Preset: <Name>` section in this `SKILL.md`, bundling any free `.ttf` font used) so next time they edit, their custom style shows up as a ready-to-pick preset.
