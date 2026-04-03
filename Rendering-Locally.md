# Rendering Locally

Detailed guide for rendering UIAO documentation in all supported formats.

## Quick Reference

| Command | Output | Location |
|---------|--------|----------|
| `quarto render --to html` | Website | `_site/` |
| `quarto render --to docx` | Word documents | `_site/` |
| `quarto render --to pptx` | PowerPoint slides | `_site/` |
| `quarto preview` | Live preview server | `localhost:4200` |
| `quarto render docs/index.qmd` | Single file | `_site/docs/index.html` |

## HTML Site (Primary)

```bash
quarto render --to html
```

This renders all 132+ `.qmd` files into a navigable website in `_site/`. The site includes:
- Navbar with Home, Architecture, Adapters, Governance, User Guides
- Table of contents per page (3 levels deep)
- Light/dark theme toggle (Cosmo/Darkly)
- Section numbering and code folding

### Live Preview

```bash
quarto preview
```

Opens a browser with live reload — changes to `.qmd` files re-render automatically.

## Word Documents (DOCX)

```bash
quarto render --to docx
```

Uses `data/docx-reference.docx` as the style template. This reference document controls:
- Heading styles (font, size, color)
- Body text formatting
- Table styles
- Header/footer content

### Replacing the Reference Template

1. Place your styled `.docx` template at `data/docx-reference.docx`
2. The template must contain Word styles that Quarto maps to (Heading 1, Heading 2, Body Text, etc.)
3. Re-render to apply

## PowerPoint Slides (PPTX)

```bash
quarto render --to pptx
```

Uses `data/pptx-reference.pptx` as the slide template. Quarto maps:
- `## Heading 2` → new slide title
- Content below → slide body
- Images → centered on slide

### Slide Level

The default slide level is 2 (`##`). Some documents override this:

```yaml
format:
  pptx:
    slide-level: 2
```

## Rendering a Single File

```bash
# Single file to HTML
quarto render docs/01_UnifiedArchitecture.qmd --to html

# Single file to DOCX
quarto render docs/01_UnifiedArchitecture.qmd --to docx
```

## Frontmatter Format Options

Each `.qmd` file specifies its output formats in the YAML frontmatter:

```yaml
---
title: "Document Title"
author: "UIAO Modernization Program"
date: today
date-format: "MMMM D, YYYY"
format:
  html: default
  docx: default
  gfm: default
---
```

The `_quarto.yml` project config provides defaults, but per-file frontmatter overrides them.

## Troubleshooting

| Problem | Cause | Fix |
|---------|-------|-----|
| `quarto: command not found` | Quarto not installed | [Install Quarto](https://quarto.org/docs/get-started/) |
| `No TeX installation detected` | Rendering to PDF without TinyTeX | Run `quarto install tinytex` or use `--to html` |
| `Error parsing YAML metadata` | Malformed frontmatter or trailing `---` | Check for stray YAML delimiters at end of file |
| `Unable to resolve link target` | Broken cross-references (old `.md` links) | Update link targets to `.qmd` extensions |
| Slow render | 132 files is a lot | Render single files during development |

## Related

- [Getting Started](Getting-Started) — initial setup
- [Adding a New Document](Adding-a-New-Document) — creating `.qmd` files
- [Troubleshooting](Troubleshooting) — full troubleshooting guide
