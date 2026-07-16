# apre-design

Rita Aceto's presentation design skill for Claude. Creates editorial, non-generic PPTX presentations built around a color palette and fonts you provide — strong visual hierarchy, a real layout grammar, and a transformation lens that turns raw text into visuals instead of bullet points.

## What it does

- Asks for your color palette and fonts before designing anything — never imposes a default theme
- Presents 3 distinct layout directions as mockups so you can pick a visual direction before content is generated
- Applies a "transformation lens" that converts stats, comparisons, processes, and lists into metric tiles, splits, timelines, and card grids instead of bullet points
- Outputs a real `.pptx` file (via `python-pptx`), ready to open in PowerPoint or Keynote
- Can build a new deck from scratch, redesign an existing PPTX, or enhance one in place

## Installing

Add the marketplace this plugin ships in, then install:

```
/plugin marketplace add <marketplace-repo-url-or-path>
/plugin install apre-design
```

Or drop the `.plugin` file into Cowork / Claude Code and accept the install prompt.

## Using it

Trigger it by asking Claude to build, convert, or redesign a presentation. It will ask for:

1. Purpose, length, content readiness, and density (speaker-led vs. reading-first)
2. Your color palette (hex codes, brand colors, a reference image, or a vibe)
3. Your fonts (a specific font, a style, or brand guidelines)

Then it proposes layout directions before generating the final `.pptx`.

## License

MIT
