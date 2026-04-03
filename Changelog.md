# Changelog

Notable documentation milestones and wiki updates. Newest entries first.

---

## 2026-04-03

### Wiki Created
- Created wiki with 16 pages covering contributors, governance, stakeholders, and operations
- Pages: Getting Started, Rendering Locally, Adding a New Document, Working with Adapters, CI/CD Pipeline, Diagram Standards, Style Guide Summary, Format Decision Matrix, YAML Data Schemas, Architecture Decision Records, Project Overview, Glossary, Compliance Mapping, Troubleshooting, Meeting Notes, Changelog

### GitHub Pages Deployed
- Enabled GitHub Pages with GitHub Actions as deployment source
- Live site: [whalermike.github.io/uiao-docs](https://whalermike.github.io/uiao-docs/docs/index.html)
- All 132 `.qmd` files rendering to HTML automatically on push to `main`

### CI/CD Pipeline Fixed
- Removed invalid `setup-tinytex@v2` action from `build-docs.yml` and `pr-preview.yml`
- Replaced invalid `input-dir` with `render: [docs/**/*.qmd]` glob in `_quarto.yml`
- Added `--to html` to CI render commands (skips PDF which requires TinyTeX)
- Fixed `upload-artifact` version (v7 → v4) in `pr-preview.yml`
- Fixed trailing `---` in `executive_summary_v1.0.qmd` causing YAML parse error
- Added concurrency group to prevent overlapping Pages deployments

### Canon Style Guide Artifacts Implemented
- Updated `data/style-guide.yml` v1.0 → v1.1 (added core_principles, security_and_cloud, no_hallucination_protocol)
- Added `technical_specification` variant to `data/document-skeleton.yml`
- Created `data/format-decision-matrix.yml` (9 use cases × 5 documentation families)
- Created `docs/governance/technical-spec-template.qmd`
- Created `docs/governance/format-decision-matrix.qmd`
- Created `docs/governance/documentation-landscape.qmd` with PlantUML diagram

### Quarto Pipeline Implemented
- Created `_quarto.yml` project configuration (website type, HTML/DOCX/PPTX formats)
- Renamed 134 `.md` files to `.qmd` via `git mv`
- Created `build-docs.yml` and `pr-preview.yml` workflows
- Created placeholder reference templates (`data/docx-reference.docx`, `data/pptx-reference.pptx`)
- Replaced Mermaid test diagram with PlantUML in `architecture.qmd`
- Fixed `.gitignore` (removed `*.qmd` rule, scoped DOCX/PPTX ignores)

---

_Add new entries above this line._
