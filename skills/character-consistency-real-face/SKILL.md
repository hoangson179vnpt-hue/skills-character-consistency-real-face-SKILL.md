---
name: character-consistency-real-face
description: Maintain strict character consistency across multiple scenes and lock a real person's face onto a character without identity drift or facial distortion. Use when generating multi-shot videos, storyboards, or scenes featuring a consistent character or a real person's likeness.
---

# Character Consistency & Real Face Lock

Use this skill to keep a character consistent across shots and preserve a real person's facial identity when placing them into scenes or videos.

## Core Principles

1. **Lock Real Face Identity First**
   - Anchor on the real person's core facial features (eye shape, eyebrows, nose bridge/tip, lip shape, jawline, skin tone, and natural expression) rather than beautifying or altering bone structure.
   - Keep lighting and angle compatibility in mind: extreme side profiles, heavy shadows covering half the face, or rapid head turns increase identity drift.

2. **Separate Identity Preservation from Motion**
   - Generate clean, well-lit reference/keyframe images first before animating into video clips.
   - Keep camera and head/body movements controlled (e.g., *slow push-in*, *subtle head turn*, *gentle eye blink/smile*, *breeze moving hair or clothes*) so the locked face stays recognizable.

3. **Maintain Full-Character Continuity Across Shots**
   - Define a **Character Bible** once and reuse it across all shots: face/likeness anchor, hair length/style/color, outfit/accessories, body build/age vibe, and recurring visual props.
   - Note what changes per shot (pose, expression, camera distance, lighting, background) versus what stays fixed.

## Workflow

1. **Extract Character & Face Anchor**
   - Summarize the real face traits and character look from the reference photo(s) or description.
   - Flag any risk factors (harsh shadows, obscured face, extreme angles, fast action) that could break likeness.

2. **Build the Character Bible**
   - Write a reusable **Character Anchor (EN)** block containing fixed facial/likeness cues, hair, clothing, and visual style.

3. **Generate Shot-by-Shot Prompts**
   - For each shot, combine: **Fixed Character Anchor** + **Shot Action/Pose/Expression** + **Camera/Framing/Lighting**.
   - Keep motion subtle enough to preserve facial structure and likeness across the clip.

4. **Provide Face-Lock & Continuity Notes**
   - Specify whether to lock via reference image/keyframe first, face-swap/face-lock pass after or before motion, and how to match lighting/skin tone across cuts.

## Output Format

Start with:
- **Character Bible & Face Anchor (EN):**

Then for each shot, return:
- **Shot # & Framing:**
- **Motion / Generation Prompt (EN):**
- **Face-Lock & Continuity Notes:**
