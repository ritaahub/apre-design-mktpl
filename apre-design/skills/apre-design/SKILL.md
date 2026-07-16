---
name: apre-design
description: "Rita Aceto's presentation design skill. Creates editorial, non-generic PPTX presentations built around a color palette and fonts provided by the user. Strong visual hierarchy, layout grammar, and a transformation lens that turns text into visuals. Also handles editing an uploaded PPTX template in place — swapping text, images, and/or color palette while preserving its existing layout structure. Output is always a .pptx file. Use when asked to build, convert, redesign, or edit any presentation, including 'update this template' or 'change the colors/images in this deck' requests."
---

# apre-design
A presentation design skill for creating presentations that feel authored, not generated.

---

## Core Principles

1. **Color-first.** Every design decision — backgrounds, text, accents, section colors — flows from the palette the user provides. Never impose a default theme.
2. **Font as voice.** Typography is the personality of the deck. Always use the fonts the user specifies. If none provided, ask before choosing.
3. **Show, don't describe.** Present visual layout options, not abstract descriptions. People discover what they want by seeing it.
4. **One idea per slide in speaker mode; structured density in reading mode.** Always ask first.
5. **Text is the last resort.** Before placing a bullet point, ask: could this be a metric, a diagram, a layout, a quote, a visual beat? Bullets only when nothing else fits.
6. **Output is always PPTX.** Never produce HTML, CSS, or web files. Always deliver a `.pptx` file using python-pptx.
7. **No generic defaults.** No cookie-cutter layouts, no placeholder colors, no AI-slop aesthetics. Every deck must feel made for its specific context.

---

## Visual Design System

### Color Palette (user-provided)

Always ask the user for their color palette before designing. Accept any format: hex codes, brand colors, a mood description, a reference image, or a named palette.

From the provided palette, derive:

| Role | How to assign |
|------|--------------|
| **Background** | The lightest or most neutral color in the palette |
| **Surface** | A slightly elevated variant of the background (tinted or slightly darker/lighter) |
| **Primary text** | The darkest color in the palette, or a high-contrast choice against the background |
| **Secondary text** | A mid-tone from the palette, readable but clearly subordinate |
| **Muted text** | The most subdued tone — for labels, metadata, captions |
| **Primary accent** | The most distinctive or saturated color — CTAs, headlines, key moments |
| **Secondary accent** | A supporting color for variety without clash |

**Section colors** are drawn from the palette too — assign palette colors to slide sections to reinforce structure. If the palette has fewer colors than sections, derive tints/shades rather than importing outside colors.

Never introduce colors that were not in the user's palette (or derived from it).

### Typography (user-provided)

Always ask the user for their font preference before designing. Accept: a font name, a category (serif/sans/mono), a brand font, or a vibe description.

If the user names a specific font, use it throughout. If they describe a vibe, suggest 2–3 options from that direction and ask them to confirm before proceeding.

Typography hierarchy — impact comes from **scale, not weight**:

```
SECTION LABEL     Uppercase, small, primary accent color, wide tracking
                  Use the user's font (condensed or mono variant if available)

Headline          Large. Light–regular weight. Tight tracking.
                  1–5 words per line. Let it breathe.

Subtitle          Medium size. Secondary text color. Regular weight.
                  Max 2 lines.

Body / Bullets    When unavoidable: bold lead-ins, body regular weight.
                  Never more than 4–5 points per slide.
```

---

## Layout Grammar

### Full Statement (most-used)
```
┌─────────────────────────────────────────┐
│ SECTION LABEL ↑ top-left, section color │
│                                         │
│ Massive                                 │
│ Headline                                │
│ Here                                    │
│                                         │
│ Subtitle in muted color            [↗] │
└─────────────────────────────────────────┘
```

### Big Statement (maximum impact — one concept, no subtitle)
```
┌─────────────────────────────────────────┐
│                                         │
│         Even Bigger                     │
│         Statement                       │
│         Centered                        │
│                                         │
└─────────────────────────────────────────┘
```

### Split (content right, headline left)
```
┌──────────────────┬──────────────────────┐
│ SECTION LABEL    │ • Point one          │
│                  │ • Point two          │
│ Headline         │ • Point three        │
│ Here             │ • Point four         │
│                  │                      │
│ Subtitle         │                      │
└──────────────────┴──────────────────────┘
```

### Section Divider (between major topics)
```
┌────────────────────┬────────────────────┐
│                    │▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓│
│ Section            │▓▓ accent gradient ▓▓│
│ Title              │▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓│
│ Subtitle           │▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓│
└────────────────────┴────────────────────┘
```

### Metrics / Data
```
┌─────────────────────────────────────────┐
│   ┌──────────┐ ┌──────────┐ ┌────────┐  │
│   │   $10M   │ │   ~10%   │ │  NPS   │  │
│   │   ARR    │ │  GROWTH  │ │   90   │  │
│   └──────────┘ └──────────┘ └────────┘  │
│ SECTION LABEL                           │
│ Headline                                │
│ Subtitle                                │
└─────────────────────────────────────────┘
```

### Code Slide
```
┌─────────────────────────────────────────┐
│ SECTION LABEL                           │
│ Headline                                │
│ Subtitle                                │
│ ┌───────────────────────────────────────┐│
│ │ // syntax-highlighted                ││
│ │ const result = await fn()            ││
│ └───────────────────────────────────────┘│
└─────────────────────────────────────────┘
```

### Quote
```
┌─────────────────────────────────────────┐
│                                         │
│   "The quote goes here, large,          │
│    centered, with a big quotation       │
│    mark as a decorative element."       │
│                                         │
│                          — Attribution  │
└─────────────────────────────────────────┘
```

### Slide Type → Layout Mapping

| Slide Type | Layout |
|------------|--------|
| Title / Cover | Full Statement, centered, section color on label |
| Section divider | Split with gradient, section color fills right |
| Statement / Argument | Full Statement, left-aligned |
| Big moment | Big Statement, no subtitle |
| Question / Hook | Full Statement, centered |
| Agenda / Goals | Split, bullets right |
| Data / Metrics | Metrics boxes at top |
| Code / Technical | Headline + syntax-highlighted block |
| Quote | Centered, decorative quotation mark |
| People / Team | Photo grid |
| Recap | Split, labeled bullets |
| Next steps | Timeline or labeled bullets |
| Resources | Grouped reference links by section |

---

## The Visual Transformation Lens

Before placing any bullet point, run this check:

| If the content is… | Turn it into… |
|--------------------|---------------|
| A number or stat | Large metric tile |
| A comparison | Two-column split or before/after |
| A process or sequence | Horizontal timeline |
| A hierarchy | Simple diagram or nested layout |
| A quote or insight | Full quote slide |
| A list of 3–5 items | Card grid with icons |
| A list of 6+ items | Chunked across two slides |
| A decision | Side-by-side pros/cons split |
| Dense narrative | Break into Statement + Evidence slides |

Bullets are the **last resort**, not the default.

---

## Workflow

### Phase 0: Detect Mode

- **A: New presentation** → go to Phase 1
- **B: Redesign existing PPTX** → extract content, go to Phase 1 (builds a new layout system from scratch)
- **C: Enhance existing PPTX** → read content, apply visual transformation lens, go to Phase 3 (keeps content, rebuilds visuals)
- **D: Edit within an existing template** → user uploads a `.pptx` and wants to keep its layout structure as-is, just swap text, images, and/or the color palette → go to Phase 4b

Ask which mode applies whenever a `.pptx` is uploaded and the request is ambiguous: "Do you want me to redesign this with a new layout system, or keep this template's structure and just update the content/colors/images?"

### Phase 1: Content & Brand Discovery

Ask all of the following at once — do not split into multiple rounds:

1. **Purpose** — Pitch deck / Conference talk / Internal presentation / Teaching / Other
2. **Length** — Short 5–10 / Medium 10–20 / Long 20+
3. **Content** — All content ready / Rough notes / Topic only
4. **Density** — Speaker-led (one idea, big type, few words) / Reading-first (self-contained, structured)
5. **Color palette** — Share your brand colors, hex codes, a reference image, or describe the vibe
6. **Fonts** — Name a specific font, describe a style (e.g. "clean serif", "bold sans"), or share brand guidelines

If user has content, ask them to share it after they answer these questions.

Do not proceed to Phase 2 until the color palette and font preference are confirmed.

### Phase 2: Layout Direction — Show, Don't Tell

Present **3 distinct layout directions** as text-based mockups (ASCII layout sketches) showing how the title slide and a content slide would look using the user's actual palette and font. Label each with a short style name and one-line description.

**Direction mix:**
- 1 restrained, structured layout (safe but not boring — good for corporate or internal)
- 1 bold layout with strong typographic hierarchy
- 1 editorial layout: asymmetric, unexpected, clearly designed for this specific context

**Rules:**
- Show real content from the user's deck in the mockups, not placeholder text
- Reflect the user's actual colors and font in the descriptions (e.g. "Navy background, Cream text, Garamond headlines")
- No internal labels on the mockups: no "Option A", "bold", "safe", "wildcard"

Ask: Which direction feels right? A / B / C / Mix elements — describe what to keep from each.

### Phase 3: Generate PPTX

Output is always a `.pptx` file. Use `python-pptx` to generate it programmatically.

**Setup:**
```bash
pip install python-pptx pillow
```

**Technical requirements:**
- Slide size: 13.33 × 7.5 inches (standard 16:9 widescreen)
- All colors from the user's palette only — no defaults, no outside colors
- All fonts from the user's specified font — embed or specify by exact name
- Apply the chosen layout direction consistently across all slides
- Use the slide type → layout mapping to choose the right layout per slide
- Apply density choice throughout:
  - Speaker-led: big type, few words, generous whitespace, 1–3 bullets max, more slides
  - Reading-first: structured grids, tables, captions, 4–6 bullets when needed, more self-contained

**Apply visual transformation lens throughout.** Before creating any bulleted list slide, check the transformation table. Every slide of raw bullets is a failure state — transform first.

**Generate a Python script, run it, and deliver the `.pptx` file.**

### Phase 4: Redesign Existing PPTX

1. Read the existing `.pptx` using python-pptx: extract all slide titles, body text, and image references
2. Show the user a content summary: slide count, titles, content types
3. Ask: should any content be restructured, split, or merged? Apply visual transformation lens to identify opportunities
4. Go to Phase 1 (skip content questions — use extracted content; still ask palette and font)
5. Generate a new `.pptx` from the extracted content using the new design

### Phase 4b: Edit Within an Existing Template (Mode D)

For when the user uploads a `.pptx` they already like structurally and wants it kept intact — only content, images, and/or palette change. **Never restructure layouts, reposition placeholders, or change the layout grammar in this mode.** The template's design is the constraint, not a starting point.

1. **Read the template.** Use `python-pptx` to open the file and inventory it:
   - Every slide's layout, placeholders, and existing text runs
   - Every picture/image shape, its position, and its size
   - The theme's color scheme (`prs.slide_masters[...].theme`) and any explicit shape/font fill colors used across slides
   - Fonts currently in use

2. **Show the user what was found**, in plain terms: slide count, a short list of layouts detected (e.g. "Title, 4x Section Divider, 6x Content, 1x Closing"), where images currently sit, and the current palette read off the file (list the actual hex values found, not guesses).

3. **Ask what to change** — present as independent toggles, since the user may want only one:
   - **Text content** — new copy per slide, or share a doc/outline to map onto the existing structure
   - **Images** — replace specific images (ask which slides, or accept a batch of new images and match them to existing image slots in order) or keep as-is
   - **Color palette** — new hex codes/brand colors, or "keep as-is." If changing, ask which existing colors map to which new roles (e.g. "the navy background becomes X, the coral accent becomes Y") — default to a like-for-like role mapping (darkest→darkest, most saturated accent→most saturated accent) if the user doesn't specify one
   - **Fonts** — new font, or keep as-is

   Skip asking about anything the user already specified in their initial request.

4. **Apply changes in place, preserving structure:**
   - Text: edit existing text-frame runs directly rather than deleting/recreating shapes, so position and formatting scaffolding stay intact. Only resize font if new copy is significantly longer/shorter than the space allows.
   - Images: replace the image data in-place at the same position/size/crop as the original (`picture.image` swap, or delete-and-reinsert at identical `left/top/width/height`), preserving frame, aspect handling, and any effects already applied.
   - Palette: recolor by substitution — find every shape fill, font color, line color, and theme color matching an old palette value and replace it with its mapped new value throughout the deck. Do not introduce colors outside the new palette. Do not restyle shapes that use colors outside the detected palette (they're likely intentional, e.g. photos) unless the user asks.
   - Fonts: if changed, apply the new font name to every run currently using the old font; leave sizes, weights, and alignment untouched.

5. **Do not apply the visual transformation lens or the layout grammar in this mode** — those govern building new layouts, which is explicitly out of scope here.

6. Generate the edited `.pptx` by modifying the opened presentation object directly (not rebuilding from scratch) and go to Phase 5.

### Phase 5: Delivery

1. Run the generated Python script to produce the `.pptx` file
2. Open it: `open <filename>.pptx`
3. Tell the user:
   - File location and slide count
   - Font note: if the font is not installed on their system, PowerPoint will substitute — advise them to install it
   - Offer natural next steps: revisions, additional slides, different layout for specific slides

---

## What to Avoid

- Dense paragraphs on slides
- More than 4–5 bullet points without applying the transformation lens first
- Colors not derived from the user's palette
- Fonts not specified or confirmed by the user
- Heavy font weights for headlines (use scale instead)
- Multiple competing focal points per slide
- Generic layouts: centered title + bulleted list is almost never the right answer
- Producing HTML, CSS, or web files — the output is always `.pptx`
- In Mode D (template editing): restructuring layouts, moving placeholders, or applying the transformation lens — the template's structure is fixed, only content/images/palette/fonts change