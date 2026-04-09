# Getting Started

This guide walks you through setting up the UIAO documentation environment on your local machine.

## Prerequisites

| Tool | Version | Purpose |
|------|---------|---------|
| [Git](https://git-scm.com/) | 2.40+ | Version control |
| [Quarto](https://quarto.org/docs/get-started/) | 1.4+ | Multi-format document rendering |
| Text editor | Any | VS Code recommended (has Quarto extension) |

## 1. Clone the Repository

```bash
git clone https://github.com/WhalerMike/uiao-docs.git
cd uiao-docs
```

## 2. Install Quarto

Download and install from [quarto.org/docs/get-started](https://quarto.org/docs/get-started/):

- **Windows**: Download the `.msi` installer
- **macOS**: `brew install quarto` or download `.pkg`
- **Linux**: Download the `.deb` or `.tar.gz`

Verify installation:

```bash
quarto --version
```

## 3. Understand the Project Structure

```
uiao-docs/
├── _quarto.yml              # Quarto project configuration
├── docs/                    # All .qmd source files (rendered content)
│   ├── index.qmd            # Home page
│   ├── 01_UnifiedArchitecture.qmd
│   ├── adapters/            # Adapter subsystem docs
│   ├── adr/                 # Architecture Decision Records
│   ├── governance/          # Governance docs (style guide, decision matrix)
│   ├── images/              # PlantUML diagrams, generated images
│   ├── onboarding/          # Onboarding guides
│   ├── patterns/            # Design patterns
│   └── user-guides/         # End-user guides
├── data/                    # YAML data schemas (single source of truth)
│   ├── style-guide.yml      # Machine-readable style rules
│   ├── document-skeleton.yml
│   ├── format-decision-matrix.yml
│   ├── program.yml          # Program metadata
│   └── ... (30 total YAML files)
├── scripts/                 # Validation and link-checking scripts
├── .github/workflows/       # 25 CI/CD workflows
└── _site/                   # Rendered output (git-ignored)
```

## 4. Render the Documentation

```bash
# Render the full HTML site
quarto render --to html

# Preview with live reload
quarto preview
```

The rendered site appears in `_site/`. Open `_site/docs/index.html` in your browser.

## 5. Render Other Formats

```bash
# Word documents (uses data/docx-reference.docx for styling)
quarto render --to docx

# PowerPoint slides (uses data/pptx-reference.pptx for styling)
quarto render --to pptx
```

> **Note:** PDF rendering requires TinyTeX (`quarto install tinytex`). HTML, DOCX, and PPTX work without it.

## 6. VS Code Setup (Recommended)

1. Install the [Quarto extension](https://marketplace.visualstudio.com/items?itemName=quarto.quarto)
2. Open the `uiao-docs` folder as a workspace
3. Use `Ctrl+Shift+K` to preview any `.qmd` file

## Next Steps

- [Rendering Locally](Rendering-Locally) — detailed render workflows
- [Adding a New Document](Adding-a-New-Document) — create your first `.qmd` file
- [CI/CD Pipeline](CI-CD-Pipeline) — how automated builds work
> **Purpose:** Walks new contributors through cloning the repository, installing prerequisites, and producing their first local render.
> **Audience:** Developers, contributors, and pipeline maintainers.
> **Cross-Links:** [UIAO Canon (Read the Docs)](https://whalermike.github.io/uiao-docs) | [Source Repository](https://github.com/WhalerMike/uiao-docs)

