# UIAO Documentation Wiki

Welcome to the **Unified Identity & Access Operations (UIAO)** documentation wiki — the companion knowledge base for the [uiao-docs repository](https://github.com/WhalerMike/uiao-docs).

## Quick Links

| Resource | Description |
|----------|-------------|
| [Live Documentation Site](https://whalermike.github.io/uiao-docs/docs/index.html) | Rendered HTML documentation (auto-deployed from main) |
| [Repository](https://github.com/WhalerMike/uiao-docs) | Source of truth — Quarto `.qmd` files, YAML data schemas, CI/CD workflows |
| [uiao-core](https://github.com/WhalerMike/uiao-core) | Core codebase — YAML canon, OSCAL generation, adapter framework |

## What Is This Wiki For?

This wiki serves as a **living operational guide** for contributors, reviewers, and stakeholders. While the main repository holds the canonical documentation (rendered via Quarto), this wiki covers:

- **How-to guides** for common tasks (rendering locally, adding new documents, working with adapters)
- **Architecture decisions** and rationale not captured in ADRs
- **Onboarding** for new team members and contributors
- **Troubleshooting** common build, render, and CI/CD issues
- **Meeting notes** and working-group decisions
- **Glossary** of UIAO-specific terminology

## Documentation Pipeline

The UIAO documentation pipeline uses **Quarto** to produce multi-format output from a single source:

```
.qmd source files → Quarto → HTML (GitHub Pages)
                            → DOCX (styled via reference template)
                            → PPTX (styled via reference template)
```

- **Diagrams**: PlantUML (server-rendered PNG) and Gemini AI-generated images
- **Style authority**: `data/style-guide.yml` → `docs/STYLE-GUIDE.qmd`
- **Format decisions**: `data/format-decision-matrix.yml`
- **CI/CD**: Pushes to `main` auto-build and deploy to GitHub Pages

## Wiki Pages

_Pages will be added as the project evolves. See the sidebar for the full list._