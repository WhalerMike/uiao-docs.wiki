# Adding a New Document

How to create a new `.qmd` document and integrate it into the UIAO documentation site.

## 1. Choose the Right Location

| Content Type | Directory | Example |
|-------------|-----------|---------|
| Architecture docs | `docs/` | `docs/01_UnifiedArchitecture.qmd` |
| Adapter specs | `docs/adapters/` | `docs/adapters/database-adapters.qmd` |
| ADRs | `docs/adr/` | `docs/adr/0005-dev-repo-promotion-workflow.qmd` |
| Governance | `docs/governance/` | `docs/governance/format-decision-matrix.qmd` |
| User guides | `docs/user-guides/` | `docs/user-guides/README.qmd` |
| Onboarding | `docs/onboarding/` | New contributor guides |
| Design patterns | `docs/patterns/` | Reusable architectural patterns |

## 2. Create the File

Create a new `.qmd` file with the standard UIAO frontmatter:

```yaml
---
title: "Your Document Title"
author: "UIAO Modernization Program"
date: today
date-format: "MMMM D, YYYY"
format:
  html: default
  docx: default
---
```

### Frontmatter Notes

- **`title`**: Use descriptive, human-readable titles
- **`author`**: Always `"UIAO Modernization Program"` for official docs
- **`date: today`**: Auto-generates the render date
- **`format`**: Include `html` at minimum; add `docx` and/or `pptx` as needed
- Do **not** include `pdf: default` unless you have TinyTeX installed locally
- **`gfm: default`**: Optional — produces GitHub-Flavored Markdown output

## 3. Write Content

Follow the [Style Guide](Style-Guide-Summary):

- Use `##` for major sections, `###` for subsections
- Tables use standard Markdown pipe syntax
- Diagrams use PlantUML (not Mermaid) — see [Diagram Standards](Diagram-Standards)
- Cross-reference other docs with relative links: `[Architecture](../01_UnifiedArchitecture.qmd)`

### Referencing YAML Data

Many documents pull from `data/*.yml` schemas. Reference them explicitly:

```markdown
> This section is generated from `data/vendor-stack.yml`.
```

## 4. Add to Navigation (Optional)

To add the document to the site navbar, edit `_quarto.yml`:

```yaml
website:
  navbar:
    left:
      - text: "Home"
        href: docs/index.qmd
      - text: "Your Section"
        href: docs/your-new-doc.qmd
```

For subdirectory documents, you can also use `_metadata.yml` in the directory for shared settings.

## 5. Test Locally

```bash
# Render just your file
quarto render docs/your-new-doc.qmd --to html

# Or preview the full site
quarto preview
```

## 6. Commit and Push

```bash
git add docs/your-new-doc.qmd
git commit -m "docs: add your-new-doc"
git push origin main
```

The CI/CD pipeline will automatically render and deploy your document to [the live site](https://whalermike.github.io/uiao-docs/docs/index.html).

## File Naming Conventions

From the Style Guide (`data/style-guide.yml`):

- Use `kebab-case` for new files: `my-new-document.qmd`
- ADRs use numbered prefix: `0006-your-adr-title.qmd`
- Numbered architecture docs use underscore prefix: `01_UnifiedArchitecture.qmd` (legacy convention)
- Always use `.qmd` extension (not `.md`)

## Related

- [Style Guide Summary](Style-Guide-Summary) — writing standards
- [Diagram Standards](Diagram-Standards) — diagram conventions
- [Rendering Locally](Rendering-Locally) — testing your changes
