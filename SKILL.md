---
name: 喜茶手绘
description: >-
  Generate minimalist hand-drawn doodle illustrations for people, literary or
  screen works, concepts, events, places, objects, products, brands, and
  photographs. Combines the rough-literary notebook doodle style with
  HEYTEA-inspired primitive black-line micro-worker figures that interact with
  the subject. One unified workflow for any input (theme word, concept, or
  uploaded photo); output is always a no-text doodle whose subject line color
  follows the source — dominant tones of an uploaded photo or the theme's
  natural color — while the micro worker stays black line on white.
  Use whenever the user asks for 手绘, 涂鸦, 简笔画, 喜茶风, 小人涂鸦, 实物加小人,
  or 照片加小人.
---

# 喜茶手绘 (Heytea Hand-Drawn Doodle)

Turn any theme or photo into one emotionally precise minimalist doodle with a tiny primitive worker interacting with the subject. This skill has one unified workflow and one output language:

1. **Rough-literary doodle** (from 手绘): minimalist marker notebook illustration about any theme; the subject's lines take color from the source.
2. **Micro-worker interaction** (from HEYTEA style): primitive black-line tiny operators that pour, carry, climb, throw, clean, inspect, push, or imagine around the subject.

There is no separate photo workflow and no text version. Every request — a theme word, a concept, an object, or an uploaded photo — goes through the same flow below. If a photo is attached, it is used as reference only: the main object is redrawn entirely as a hand-drawn doodle whose lines take the photo's dominant tones; the photograph itself is never kept as-is. Otherwise the subject is drawn and its lines take the theme's natural color. Output is always a no-text hand-drawn doodle: no titles, no captions, no labels, no lettering, no numbers.

This is a style workflow, not an official HEYTEA asset generator. Do not add HEYTEA logos, official mascots, official packaging marks, or claims of brand affiliation unless the user supplies authorized assets and explicitly asks to use them.

## Defaults

Use these defaults unless the user overrides them:

- Theme type: infer automatically
- Style variant: `rough-literary`
- Output mode: generate the image
- Mood: infer from the theme; do not force loneliness, coldness, or absurdity
- Symbols: choose 2; allow 1-3
- Composition: one subject near the lower center
- Background: plain white with approximately 70-80% empty space
- Palette: subject **line color only** follows the source — dominant tones of the uploaded photo, or the theme's natural representative color — applied to the doodle **contour lines only**, never as fill areas or solid color blocks; micro worker and its action marks stay pure black; white background only
- Hand-drawn quality reference: `references/style-reference/no-text-doodle-reference.png` — the approved example of the desired doodle look; use it to anchor line roughness, stroke wobble, white-space ratio, and micro-worker proportions
- Micro-worker interaction: core capability; add one micro worker when the subject or photo suggests any action story
- Text/lettering: never; output is always no-text
- Recognizability: suggestive rather than realistic
- Aspect ratio: 1:1 for standalone doodles; 3:4 or 2:3 portrait for photo-based outputs (default `1024x1536` when the image tool supports explicit size)
- Variants: 1

Accept natural-language requests. Do not require the user to provide a parameter object.

## Workflow

### 1. Determine the requested output

- Generate an image by default.
- Return only a production-ready prompt when the user explicitly asks for a prompt, template, or prompt optimization.
- Generate each requested variant with a separate image call; never combine variants into a contact sheet unless the user asks for one.
- Resolve the input source: a photo attached, a theme word, a concept, or a description. All inputs flow through the same workflow below; only Section 4 changes how the subject is obtained.
- **Hand-drawn quality reference:** when the image tool accepts multiple input images (check the tool schema), pass the uploaded photo (shape + color reference) together with `references/style-reference/no-text-doodle-reference.png` (hand-drawn quality reference) so the generation inherits the approved line quality. The reference image is a style anchor only — never copy its subject, layout, or composition.
- Follow the installed `imagegen` skill for built-in-first tool selection, reference-image handling, output paths, and final delivery.

Ask a question only when the theme itself is missing or an ambiguous identity would materially change the image. Infer all non-critical choices.

### 2. Select the style variant

Use `rough-literary` unless the user explicitly requests `bold-flat-accent` or clearly asks for the combined visual language of smooth thick outlines, large solid fills, a close or medium subject, and exactly one controlled accent color. Both variants follow the source-derived color rule by default; the classic black-and-white bold flat look is used only when explicitly requested.

- Do not switch branches merely because the user asks for a small brand-color accent; preserve `rough-literary` unless the rest of the request also calls for the bold flat treatment.
- Do not blend the two prompt languages. Never ask for rough wobbling marker lines and smooth near-uniform outlines in the same image.
- When `bold-flat-accent` is selected, read [bold-flat-accent.md](bold-flat-accent.md) completely and let its rendering, color, composition, symbol-count, prompt, and QA rules override the corresponding `rough-literary` rules below. Both variants remain no-text.
- Keep the shared theme analysis, research, image-tool workflow, delivery rules, and user instructions unchanged.

### 3. Build a resolved visual brief

Resolve the following fields internally before writing the model-facing prompt:

```text
theme:
theme_type:
style_variant:
core_idea:
primary_subject:
primary_action:
primary_prop:
mood:
recognition_cues:
symbolic_elements:
composition:
framing:
accent_policy:
accent_color:
color_source: photo-dominant-tones / theme-natural-color
subject_line_colors: [2-4 resolved colors used for the doodle lines]
quality_reference: (photo input only) references/style-reference/no-text-doodle-reference.png, passed alongside the photo as the line-quality anchor
photo_input: true/false
photo_reference: (photo input only) the object in the photo used as shape and color reference; it is redrawn as a doodle, never kept photographic
micro_worker:
  enabled: true/false
  action_verb: pour/throw/push/drag/climb/repair/wash/mix/inspect/point/imagine
  scale: 8-18% of subject height
  props: ladder/bucket/bag/arrow/liquid_arc/ground_line/drops/thought_bubble
aspect_ratio:
must_avoid:
```

Keep `core_idea` to one sentence. Give every symbol a clear relationship to the theme or subject.

Use stable, established knowledge for familiar themes. Research first only when the subject is obscure, ambiguous, current, or depends on precise biographical, historical, cultural, or brand facts. Prefer authoritative or primary sources when research is necessary. Do not invent factual associations merely because they are easy to draw.

### 4. Resolve and simplify the subject

One unified step: obtain exactly one primary subject.

- **No photo attached:** classify the theme and simplify it to one primary subject.
  - **Person:** Use one figure. Preserve only the gesture, expression, silhouette, hairstyle, clothing cue, or prop needed for recognition. Avoid a realistic portrait.
  - **Work:** Use one central figure or object and the work's central tension. Suggest the plot through symbols; do not reenact the full story.
  - **Concept:** Convert the abstraction into one subject plus one visual contradiction, absence, displacement, or impossible relationship.
  - **Event or era:** Use one representative figure or object, one consequence symbol, and at most one environmental hint. Avoid historical panoramas.
  - **Place:** Use one recognizable architectural or geographic contour plus at most two cultural or emotional cues. Avoid a complete landscape.
  - **Object or product:** Use the essential silhouette, one functional cue, and at most one cultural or usage association.
  - **Brand:** Use a product, service behavior, or public association. Do not add a logo, slogan, or trademark unless the user explicitly requests it.
  - When a theme fits multiple types, choose the type that produces the clearest single subject and the fewest explanatory elements.
- **Photo attached:** inspect the image and identify the one main object as the subject reference: its silhouette, the 2-4 dominant tones on its surface, the emotional hook or playful action it suggests, and one action story for the micro worker. Then redraw that object entirely as a hand-drawn doodle — rough marker contour lines in the extracted tones — instead of keeping the photograph. The photo serves only as shape and color reference; the final output must look fully hand-drawn, never photographic. Match the line quality of `references/style-reference/no-text-doodle-reference.png`: uneven broken strokes, natural wobble, variable weight, open contours, generous white space, and a primitive micro worker with naive proportions.

Both paths continue identically from Section 5.

### 5. Select 1-3 symbolic elements and add the micro-worker interaction

Generate several candidates, then select only elements that score well on:

1. Direct relevance to the theme
2. Immediate visual recognizability
3. Ability to be drawn in a few rough strokes
4. Emotional or conceptual tension
5. Non-redundancy with the other elements
6. Compatibility with ample negative space

Prefer active visual relationships over detached icons: a tilted crown on the ground is stronger than a floating crown; a shadow facing the wrong direction is stronger than an unrelated eye symbol.

**Micro-worker interaction is a core part of this skill, not optional decoration.** Before adding a micro worker, read [references/figure-guide.md](references/figure-guide.md) for the complete figure language, action grammar, and prompt templates. Key rules:

- A micro worker is a primitive black-line tiny operator, not a cute cartoon character.
- Use one clear action verb: pour, throw, push, drag, climb, repair, wash, mix, inspect, point, or imagine.
- Scale: usually 8-18% of the primary subject height.
- Build figures from short imperfect stroke segments, not one clean continuous outline.
- Keep the figure functional and faceless: blank lumpy head, no eyes, no mouth, no expression.
- The worker should make the subject feel like a tool, terrain, ingredient, machine, or stage — one action line connects them.

Reject:

- Generic decoration with no narrative role
- Several symbols expressing the same idea
- Symbols that require captions to understand
- Cliches unrelated to the specific theme
- Dense collections of props
- Cute mascot characters or chibi figures
- Multiple micro workers competing with the main subject

If the composition feels crowded, remove symbols before shrinking the empty space. Do not add more workers to compensate for a weak idea; choose a stronger action verb.

### 6. Write the model-facing prompt

Use this prompt only for `rough-literary`. For `bold-flat-accent`, use the prompt in its reference file instead. Write the final prompt in direct visual language. Substitute every bracketed field with resolved content and remove unused lines.

```text
Use case: stylized-concept
Asset type: minimalist literary notebook illustration

Primary request:
Create a minimalist hand-drawn doodle illustration about "[THEME]".

[PHOTO SECTION - include only when a photo is attached]
Source photo:
Use the uploaded image as reference only. Identify the main object — its silhouette and key recognition cues — and redraw it entirely as a hand-drawn doodle in rough marker lines colored from the photo's dominant tones ([2-4 COLORS]). Do not keep the photograph: no photo texture, no photo lighting, no realistic shading, no natural shadow. Match the hand-drawn line quality of the provided style reference image: uneven broken strokes, natural line wobble, variable line weight, open contours, sparse detail, generous white space. Place the doodled subject on a clean white or soft off-white background, about [25-45]% of canvas height, usually middle-lower or lower-right, with generous negative space. This is a vertical portrait composition ([ASPECT RATIO]).
[END PHOTO SECTION]

Core interpretation:
[ONE-SENTENCE CORE IDEA]

Main subject:
[EXPLICIT DESCRIPTION OF THE SINGLE PRIMARY SUBJECT, POSE, EXPRESSION, AND ESSENTIAL RECOGNITION CUES]
Keep the expression and body language [MOOD]. Make the subject recognizable through a few selective cues, not realistic portrait detail.
Draw the subject's **contour lines only** in source-derived colors, not black: [2-4 COLORS] taken from [the uploaded photo's dominant tones / the theme's natural representative color]. **Do not fill the subject with solid colors, washes, or shading — only the outline and detail lines carry color; the interior remains white/empty.** Keep the rough marker texture and uneven stroke quality; only the ink color changes.

Micro-worker interaction (core):
Add one small primitive black-line micro worker that interacts with the subject: [ACTION VERB AND DESCRIPTION]. The figure should look like a tiny operator drawn with an uneven black marker: blank lumpy circle-ish head made from two to four short broken strokes, no eyes, no mouth, no expression, short open-segment tube body, stiff segmented arms, blocky paddle ends, short bent dash feet, naive proportions, no detailed clothes, no hair. Scale: about [8-18]% of the subject height. Add only action-supporting props if useful: [ONE FROM ladder/bucket/bag/arrow/liquid_arc/ground_line/drops/thought_bubble]. The worker should feel like a functional mark that explains scale, action, and use, not a cute cartoon character.

Symbolic elements:
Include only [1-3] small symbolic elements:
1. [SYMBOL, PLACEMENT, AND RELATIONSHIP TO THE SUBJECT]
2. [SYMBOL, PLACEMENT, AND RELATIONSHIP TO THE SUBJECT]
3. [OPTIONAL SYMBOL, PLACEMENT, AND RELATIONSHIP TO THE SUBJECT]
Make every symbol narratively meaningful rather than decorative.

Style and medium:
Rough marker doodle, uneven hand-drawn contours, slight natural line wobble, variable line weight, loose literary notebook sketch, spontaneous but intentional, sparse details, low information density, restrained expression, subtle symbolic visual language, pure white paper background. **Colored outline lines only — no fill, no wash, no shaded areas inside shapes.** Match the stroke quality of the approved hand-drawn reference image: broken uneven lines, open contours, naive proportions, not smooth or polished. Subject lines colored in source-derived tones: [2-4 COLORS]. The micro worker and its action marks remain pure black for contrast.

Composition:
Use one clear primary subject near the lower center of the canvas. Keep approximately 70-80% of the canvas empty white space. Keep the background almost entirely blank. Separate the small symbolic elements clearly from the main silhouette. Preserve immediate thumbnail readability. Use aspect ratio [ASPECT RATIO].

Text constraint:
No text anywhere. No Chinese characters, no English letters, no numbers, no labels, no captions, no logo text, no random glyphs, no watermark. The subject is fully redrawn as a doodle; do not carry any real product label into the drawing, and do not invent new text.

Constraints:
Subject **contour lines only** in the resolved source-derived colors: [2-4 COLORS]. **No solid color fills, no color washes, no shaded areas inside the subject outline.** The subject must appear as colored marker lines on white background, not as a filled shape. Micro worker and action marks pure black on clean white only. No gray wash, gradients, complex shading, realistic lighting, detailed textures, polished digital line art, photorealism, elaborate scenery, crowds, decorative borders, comic panels, ornamental decoration, cute or chibi styling, official logos, fake brand marks, text, caption, signature, or watermark. Do not recolor the subject arbitrarily; every doodle line must read as a tone pulled from the source object or theme.

Desired result:
Make the image feel like a rough literary notebook illustration: casually drawn, emotionally exact, visually sparse, and centered on one memorable gesture, expression, or visual contradiction, with one tiny worker acting on the subject.
```

Do not rely on negative wording alone. State the desired positive appearance before the avoid list.

### 7. Generate and inspect

Use the built-in image generation tool by default.

For `bold-flat-accent`, use the QA checklist and correction prompt in its reference file.

For `rough-literary`, inspect the actual image against all of these criteria:

- One unmistakable primary subject — for photo inputs, the main object is fully redrawn as a hand-drawn doodle in source-colored marker lines, never kept as a photograph
- Subject positioned near the lower center unless overridden
- Approximately 70% or more blank white space
- Only 1-3 meaningful symbolic elements
- Subject doodle **contour lines only** colored from the source — dominant photo tones or the theme's natural color — never black, never arbitrary; **no solid color fills, washes, or shaded areas inside the subject outline**; the interior of the subject must remain white/empty like a marker sketch
- Micro worker and its action marks stay pure black, contrasting with the colored subject
- Rough, uneven marker lines rather than polished vector-like contours
- Line quality matches the approved reference (`references/style-reference/no-text-doodle-reference.png`): broken uneven strokes, natural wobble, open contours, generous white space, naive micro-worker proportions — not smooth, not clean, not render-like
- Low detail density and no completed environment
- Theme or object recognizable at thumbnail size
- Mood visible through pose or expression
- No accidental text, letter, number, label, caption, logo, signature, or watermark anywhere
- No unwanted photorealism, ornate illustration, or cute cartoon treatment
- The micro worker is present and functional: faceless, primitive, interacting with the subject, not a cute mascot

If a major criterion fails, regenerate with one targeted correction while preserving successful elements. Repeat invariants explicitly. Change only the dominant failure per iteration.

Use correction language such as:

```text
Keep the subject, pose, and symbolic elements unchanged. Simplify the image substantially, remove secondary details, increase empty white space to approximately 80%, and make the marker contours rougher, more uneven, and less polished. Keep the subject's lines in the source-derived colors ([2-4 COLORS]), the micro worker pure black, and a pure white background with no gray shading or text.
```

If the color drifted off-source (too black, too saturated, or unrelated hues):

```text
Keep the subject, pose, and composition unchanged. Correct only the color: draw every subject line in the tones taken from the source ([2-4 COLORS]), not black and not arbitrary hues. Keep the micro worker and action marks pure black. White background, no gradients.
```

If the micro worker drifted cute:

```text
Redraw the micro worker as a primitive functional mark, not a cute character. Remove all facial features, smooth curves, round hands, and chibi proportions. Use short broken stroke segments, stiff segmented arms, blocky paddle ends, and a blank lumpy head with no eyes or mouth.
```

If the subject has unwanted fill (solid color blocks, washes, or shaded areas):

```text
Remove all color fills, washes, and shaded areas from inside the subject. Keep only the colored contour outline lines. The subject's interior must remain white/empty like an unfilled marker sketch. Preserve the line colors ([2-4 COLORS]), the micro worker pure black, and the white background.
```

### 8. Deliver

- Show generated previews inline.
- For project-bound images, save the selected final asset in the workspace without overwriting an existing file unless explicitly requested.
- Report the final saved path when applicable.
- Include the final resolved prompt and generation mode in the handoff unless the user asks for only the image.

Use this response shape:

```markdown
## 成品
[image or output file path]

## 生成 Prompt
[final resolved prompt]

## 使用素材
[reference cutout assets used, if any]

## 修正 Prompt
...
```

If no image tool is available, omit `## 成品` and start with `## 生成 Prompt`.

## Core style rules

- For photo inputs, use the photo as shape and color reference only: redraw the main object entirely as a hand-drawn doodle in source-colored rough marker lines; never keep the photograph, photo texture, or photo lighting as-is. For theme inputs, draw one primary subject. Both paths must look fully hand-drawn.
- Place the subject on a clean white or soft off-white background with generous empty space.
- Color the subject's **contour lines only** from the source: extract 2-4 dominant tones from an uploaded photo's object, or use the theme's natural representative color for theme inputs. **Never fill the subject with solid color blocks, washes, or shaded areas.** The subject must read as colored outline lines on white, like a marker sketch where only the ink has been tinted. Never draw the subject in black or in arbitrary colors.
- Add one primitive black-line micro worker that interacts with the subject: pouring, carrying, tasting, climbing, cleaning, exploring, lifting, throwing, dragging, or repairing. The worker and its action marks stay pure black for contrast with the colored subject.
- Keep the hand-drawn quality aligned to `references/style-reference/no-text-doodle-reference.png`: broken uneven marker strokes with natural wobble, open contours, 70-80% white space, and a micro worker with naive proportions. The look must read as a rough notebook doodle, never as clean vector art or a photo with overlays.
- Forbid all text, letters, numbers, labels, captions, and random glyphs in every output. No title area, no lettering, no typography-led layout.
- When reference cutout assets are available, use them to anchor line weight, wobble, figure proportions, and action pose.
- Prefer 3:4 or 2:3 portrait output for photo inputs; default to `1024x1536` when the image tool supports explicit size. Use 1:1 for standalone doodles.
- Avoid polished vector illustration, cute sticker style, comic panels, gradients, dense decoration, and realistic human faces.

## When the source image is difficult

- If the background is busy, crop or isolate the main object into white space before adding doodles.
- If there are several objects, choose the one with the clearest silhouette and strongest emotional association.
- If the first result drifts toward a photo-with-overlay look, revise by saying: redraw the whole subject as hand-drawn doodle lines in the source colors; remove every photographic texture, photo lighting, and realistic shadow.
- If the subject's color drifts away from the source (black lines, oversaturated, or unrelated hues), regenerate with the source tones re-listed explicitly and the worker kept black.
- If accidental text or random glyphs leak into the result, regenerate with an explicit instruction to remove every invented character, letter, number, caption, label, and glyph, and to keep the object-and-action composition intact.

## Conflict Resolution

When instructions compete, preserve them in this order:

1. User's explicit requirements
2. One clear primary subject, fully hand-drawn (photo inputs: redrawn from the photo reference in source colors, never kept photographic)
3. The selected variant's white-background palette and rendering identity
4. Source-derived subject color: photo dominant tones or theme natural color; black reserved for the micro worker
5. The selected variant's negative-space and density rules
6. Recognizability and core expression
7. Theme-specific meaning
8. Symbolic elements
9. Micro-worker figures
10. Secondary detail

Never preserve a secondary prop by sacrificing the blank background or main silhouette.

## Evaluation

Use [references/evaluation.md](references/evaluation.md) to review outputs. For this subjective visual skill, human comparison is more important than rigid numeric assertions.

## Example: Shakespeare (theme input)

Resolve "Shakespeare" approximately as follows:

```text
Theme type: person
Core idea: A silent observer of human ambition, performance, mortality, and contradiction.
Primary subject: A simplified Shakespeare figure with a high forehead, small mustache, restrained eyes, and a minimal suggestion of an Elizabethan collar.
Mood: calm, distant, slightly weary
Micro worker: point - one tiny worker at the figure's feet pointing at the small skull, as if noting mortality.
Symbols:
- a small skull beside one hand for mortality and Hamlet
- a tilted crown on the ground for tragedy, power, and unstable rule
- a broken quill with one loose ink line for authorship and unfinished human conflict
```

Place the figure near the lower center and keep the rest of the page nearly empty. Do not add a theater, bookshelf, manuscript text, decorative frame, or detailed period costume.

## Example: Iced Drink Cup (photo input)

For a photo with an iced drink cup:

```text
Photo input: true
Photo reference: iced drink cup — its silhouette and surface tones (coral pink + warm cream + deep brown) are redrawn fully as a hand-drawn doodle
Subject line colors: coral pink + warm cream + deep brown, taken from the cup
Core idea: The cup is treated like a tiny machine being serviced.
Micro-worker action: pour - worker tips a kettle toward the cup, one liquid arc and two drops
Composition: white background, doodled cup center-lower, worker on the left at 12% of cup height
No text anywhere
```

For a photo with a pineapple char siu bao (菠萝叉烧包):

```text
Photo input: true
Photo reference: pineapple char siu bao — its silhouette and surface tones (golden yellow crust + caramel amber + red-brown char siu) are redrawn fully as a hand-drawn doodle
Subject line colors: golden yellow + caramel amber + red-brown, taken from the bun
Micro-worker action: push or lift - one tiny worker bracing against the bun with a ground line, as if moving a giant boulder
Composition: white background, doodled bun center, worker low at about 12% of subject height, one rough arrow showing motion
No text anywhere
```
