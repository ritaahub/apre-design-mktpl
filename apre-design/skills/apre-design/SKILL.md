---
name: apre-design
description: "Rita Aceto's presentation design skill. Creates editorial, non-generic PPTX presentations built around a color palette and fonts provided by the user. Strong visual hierarchy, layout grammar, and a transformation lens that turns text into visuals. Output is always a .pptx file. Use when asked to build, convert, or redesign any presentation."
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
- **B: Redesign existing PPTX** → extract content, go to Phase 1
- **C: Enhance existing PPTX** → read content, apply visual transformation lens, go to Phase 3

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