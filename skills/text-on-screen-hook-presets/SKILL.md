---
name: text-on-screen-hook-presets
description: "Use when the user asks for text on screen at the start of a video, such as \"give me three text-on-screen hook variations\", \"new hooks\", \"hook variations\", \"text hook\", \"TOS hook\", \"change the hook\", or \"opening text\", or shares a reference for an opening hook. It writes and renders opening text hooks in the Classic White style or copies a reference style and saves it as a new preset. When asked for variations, deliver the hook copy as text in chat first, labelled V1, V2, V3, and only render after the user approves one or more."
---

# Text-on-Screen Hook Presets

Writes curiosity-driven or ICP call-out **Text-on-Screen (TOS) Hooks** and renders them using a self-contained HTML/CSS/GSAP preset with a bundled free SIL OFL font, so they look native to social feeds.

This skill is **self-learning**: buyers start with one built-in style (**Classic White**), and any reference they share under **Other** becomes a new saved preset inside the skill for next time.

## Always Ask Before Rendering

Even though **Classic White** is the default, ask the user on every edit which text hook style they want:
1. **Classic White** (built-in default)
2. **Other: Share Your Own Reference** (auto-saves to your skill)
(Plus any custom presets the user has previously saved.)

## Hook Variations: Approve Copy Before Rendering

When the user asks for hook variations or new hooks (for example, "give me three text-on-screen hook variations"), first deliver the hook copy as text in chat, labelled **V1**, **V2**, **V3**. Stop there and wait for the user's feedback or approval. Do not render anything yet.

If the user wants to change or improve any of the options, share the revised copy in chat and wait again. Only render after the user approves one or more versions, and render only the approved versions. Keep the rest of the video exactly as it is.

## Hook Copy & Timing Rules

- **4 to 10 words:** Readable in a single glance on mobile.
- **Open loop + dream outcome:** Create curiosity that the next 5 seconds resolve. Write it as a second hook that reinforces the spoken opening without copying the voiceover word for word.
- **On at frame 0, hard off on a cut between 3s and 6s:** Never fade awkwardly mid-sentence. Exit cleanly on a visual cut (at least 3s on screen, normally 3s to 6s).
- **Safe zone & face protection:** Keep inside the 15% top/bottom safe zones (`y >= 288px` and `y <= 1632px` on 1080x1920) and never cover a front face or key subject on any clip the hook sits over.

## Built-In Preset: Classic White

- **Visual style:** Stacked native social-style white rounded pills (`#FFFFFF`), one per line, fused into a stacked wrap, with black text (`#000000`). No stroke, no drop shadow.
- **Typography & case:** Sentence case, matching the approved wording. Bundled free font: `assets/fonts/PlusJakartaSans.ttf` (Plus Jakarta Sans ExtraBold, weight 800).
- **Spec (1080x1920; scale proportionally for other sizes):**
  - Line 1 (or a single-line hook): `56px`, `letter-spacing: -0.5px`, `line-height: 56px`, `padding: 13px 24px 12px 24px`. If this is the final line, the CSS sets its bottom padding to `29px`.
  - Line 2 (quieter parenthetical/aside): `36px`, `letter-spacing: -0.25px`, `line-height: 36px`, `padding: 8px 24px 24px 24px`, `margin-top: -8px` (for equal-weight 2-line hooks, use `cw-line cw-1` on both lines; the CSS automatically fuses the second line)
  - Corner radius: `16px` per line
  - Default top position: `--tos-top: 294px` (move down if needed to clear a front face; never above `y = 288px`)
- **CSS file:** Copy `presets/classic_white_hook.css` and `assets/fonts/PlusJakartaSans.ttf` into the HyperFrames project.

```html
<div id="tosHook" class="tos-hook-classic-white" style="--tos-top:294px">
  <span class="cw-line cw-1">First line of your hook</span>
  <span class="cw-line cw-1">second line if needed</span>
</div>
```

The example above is an equal-weight two-line hook. For a single-line hook, emit only the first `.cw-1` span. Only use `cw-line cw-2` when the second line is a smaller parenthetical aside, for example `(here is why)`. Each line is its own centred, fit-content white pill with 16px corners; do not replace them with one shared rectangle.

Show at `0s` and hard cut off on the planned cut time (`3s` to `6s`) using GSAP (`tl.set("#tosHook", {autoAlpha:1}, 0)` and `tl.set("#tosHook", {autoAlpha:0}, TOS_OFF)`).

## Option 2: Other — Share Your Own Reference (Auto-Saves to Your Skill)

When the user picks **Other**:
1. Ask them to share a **screenshot or reference video** showing a text-on-screen hook style they want to match.
2. Use the **Watch Video Skill** (`watch-video`) approach to inspect the reference: font family/weight, font size, case, colours, pill/box shape, padding, corner radius, outline/shadow, entrance/exit motion, and vertical position.
3. Build the exact CSS/HTML preset and apply it to the current edit.
4. **Save the new preset** into this skill (under `presets/` and documented as a new `## Saved Preset: <Name>` section in this `SKILL.md`, bundling any free `.ttf` font used) so it appears as a ready-to-pick option on future edits.

## Why We Bundle the Font File

Missing system fonts are the #1 reason HTML video overlays break line wraps or silently fall back to ugly serif text. The free SIL OFL font for Classic White (`PlusJakartaSans.ttf`) is bundled directly inside `assets/fonts/` so every render matches pixel-for-pixel.
