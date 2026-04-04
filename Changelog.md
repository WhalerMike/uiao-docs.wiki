# Changelog

Notable documentation milestones and wiki updates. Newest entries first.

---

## 2026-04-04 — uiao-core Final Polish

### Directory Rename
- Renamed `canon/` → `generation-inputs/` in uiao-core to eliminate naming confusion
- Updated 29 files with path references (workflows, scripts, src/, tests/)
- All 379 tests passing after rename

### Cleanup
- Removed `DIAGRAM-STANDARDS.md` from `generation-inputs/` (lives in uiao-docs)
- Added "Intentional Exceptions" section to uiao-core README explaining `_quarto.yml` and `generation-inputs/`
- Removed stale `mkdocs.*` mypy ignore from `pyproject.toml`

---

## 2026-04-04 — Value-Focused Content & Homepage Rewrite

### Homepage Rewrite
- Rewrote `index.qmd` from a technical CLI demo page to a **Value Proposition landing page**
- New structure: The Problem → The Solution → Key Outcomes → Six Control Planes → Who This Is For → Navigation
- Uses the project's preferred framing: "drop-in overlay that restores cross-service telemetry and identity correlation in FedRAMP Moderate environments"

### New Documents
- **[Unique Features & Competitive Differentiation](https://whalermike.github.io/uiao-docs/docs/differentiation.html)** — comparison matrix: UIAO vs OpenZiti, Trestle, Commercial GRC, Native ICAM. 9-capability scoring table + deep comparison sections + references
- **[Adapter Framework](https://whalermike.github.io/uiao-docs/docs/adapter-framework.html)** — concept, contract, adapter lifecycle diagram, planned adapters table, EVE-NG proof-of-concept with code skeleton, 5-step "build your own adapter" guide (629 lines)

### Navigation Updates
- Added "Overview" section to sidebar (Differentiation, Adapter Framework)
- Added Adapter Framework to navbar Adapters dropdown

---

## 2026-04-03 — Engine Fixes, v2.0.0 Releases, Branch Cleanup

### uiao-core Test Suite
- Fixed all **22 test failures** → **379 passed, 0 failed** (was 345 passed, 22 failed)
- Control library tests: updated for `control-id` (hyphenated) YAML schema
- Integration tests: fixed import names (`build_docs/oscal/poam/charts`)
- E2E tests: corrected `build_docs()` API kwargs
- Local sync tests: properly mocked HTTP calls
- E2E atlas flow: fixed NetworkEnforcer class/method names, mocked vManage session
- Overlay loader: fixed imports from uiao_core.generators.docs, OVERLAYS_DIR monkeypatch
- CyberArk sync: fixed mock data file path resolution
- Updated 3 workflows to use pyproject.toml instead of deleted requirements.txt
- Created `scripts/html_template.html` (Pandoc template, Microsoft Learn brand)

### Dependency Cleanup
- Removed MkDocs, mkdocs-material, mkdocs-mermaid2-plugin, pymdown-extensions from `pyproject.toml`
- Updated Documentation URL to point to uiao-docs rendered site
- Removed `mkdocs.yml`, `requirements.txt`, `_extensions/uiao-filters/` from repo
- Removed 5 duplicated root `.md` files (FORMAT-CANON, USAGE, AGENTS, UIAO-MEMORY, UIAO-7DAY-GRADING-RUBRIC)

### v2.0.0 Releases
- Tagged [v2.0.0 on uiao-docs](https://github.com/WhalerMike/uiao-docs/releases/tag/v2.0.0) — SSOT enforcement, 44 PlantUML diagrams, structured navigation
- Tagged [v2.0.0 on uiao-core](https://github.com/WhalerMike/uiao-core/releases/tag/v2.0.0) — engine focus, 364 tests green, cleaned dependencies

### Branch Cleanup
- Pruned **45 stale branches** from uiao-core (47 → 2: `main` + `gh-pages`)
- All were old Copilot PR branches that had been merged or abandoned

### Repo Descriptions Updated
- uiao-docs: "UIAO Modernization Atlas — canonical documentation, Quarto pipeline, YAML schemas"
- uiao-core: "UIAO generation engine — OSCAL output, adapter framework, Python tooling, drift detection"
- Branch protection enabled on both repos

---

## 2026-04-03 — PlantUML Diagrams & Cross-Repo Sync

### PlantUML Diagrams
- Replaced **44 Mermaid TODO placeholders** with server-rendered PlantUML PNG images across 23 `.qmd` files
- Consistent styling: white background `#FFFFFF`, navy borders `#1B3A5C`, light blue fills `#E8F0FE`
- Two conversion types: Mermaid source → PlantUML syntax, and context-inferred diagrams for v1.0 files
- 8 Gemini AI image placeholders in `leadership_briefing_v1.0.qmd` remain for future AI generation

### Cross-Repo Data Sync
- Created `sync-data-to-core.yml` workflow — pushes `data/` changes to `uiao-core` on every `main` push
- Requires `UIAO_CORE_SYNC_TOKEN` secret (PAT with repo scope)
- Ensures `uiao-docs/data/` remains the SSOT for YAML schemas while `uiao-core` stays functional
- Added `uiao-core/data/README.md` documenting the sync relationship

### uiao-core Reference Fixes
- Updated `PROJECT-CONTEXT.md` to reference `uiao-docs` for documentation
- Simplified `_quarto.yml` (docs rendering moved to uiao-docs)
- Updated `canon/DIAGRAM-STANDARDS.md` (Mermaid CLI → PlantUML)
- Fixed `scripts/generate_diagrams.py` and `quarto_pre_render.py` paths
- Added uiao-docs context notes to 6 Jinja2 templates

---

## 2026-04-03 — SSOT Enforcement & Wiki Overhaul

### SSOT Enforcement (Cross-Repo)
- **Removed 91 duplicated documentation files from `uiao-core/docs/`** (-19,064 lines)
  - All 22 numbered canon documents (00–20), all Phase 5 docs, all v1.0 specs, all adapters, ADRs, governance, and supporting docs were exact copies of files in `uiao-docs`
  - `02_CanonSpecification` had already diverged between repos — confirming drift risk
  - `uiao-core/docs/` now contains only non-document assets (images, pitch deck, planner CSV)
- Added `uiao-core/docs/README.md` pointing to `uiao-docs` as canonical source
- **Rewrote `uiao-core/README.md`**: now describes itself as "Generation Engine & Adapter Framework" (not "Canonical Repository")
- **Rewrote `uiao-docs/README.md`**: asserts canon ownership, adds ownership table, removes old shared README that was identical to uiao-core's
- Both READMEs now link to the [SSOT Policy](Repository-Ownership-and-SSOT-Policy) wiki page

### Wiki Overhaul
- **Slimmed wiki from 25 to 17 pages** (net -723 lines)
- Created [Repository Ownership & SSOT Policy](Repository-Ownership-and-SSOT-Policy) page — definitive ownership table, duplication rule, decision tree for new content
- **Deleted 9 pages** that duplicated the canon/rendered site:
  - Project Overview, Control Planes, Zero Trust Architecture, Vendor Technology Stack, Compliance Mapping, OSCAL Integration, Modernization Roadmap, Glossary, Meeting Notes
- Rewrote Home page (operational scope only, explicit "is/is-not" section)
- Restructured sidebar with new Policy section
- Updated CI/CD Pipeline page (5 active / 16 disabled)
- Converted Workflow Cleanup Guide to historical record
- Rewrote Governance and Drift Detection (operational procedures only, no architecture theory)
- Updated Repository Structure (124 .qmd files, 5 active workflows)

---

## 2026-04-03 — CI Stabilization & Navigation

### Workflow Stabilization
- Disabled 4 workflows pending missing dependencies (set to `workflow_dispatch` with `# DEPRECATED` header)
  - `crosswalk-regeneration.yml` (missing `scripts/update_crosswalks.py`)
  - `compliance-mapping.yml` (same missing script)
  - `security-scan.yml` (requires `pyproject.toml` for `pip install -e .`)
  - `validate-workflow-serialization.yml` (same `pip install` issue)
- **5 active workflows now all passing**: `build-docs.yml`, `pr-preview.yml`, `changelog.yml`, `repo-hygiene.yml`, `verify-signatures.yml`

### Mermaid → PlantUML Migration
- Fixed 224 broken inline image references from `assets/images/mermaid/` → `docs/images/`
- Converted 28 fenced `mermaid` code blocks to `text` blocks with PlantUML conversion notes
- Updated 6 governance/standards documents to reflect PlantUML + Gemini image standard:
  - `DIAGRAM-STANDARDS.qmd`, `FORMAT-CANON.qmd`, `PROJECT-CONTEXT.qmd`, `USAGE.qmd`, `BRIEFING-SPEC.qmd`, `diagram-review.qmd`
- Replaced 8 broken `../visuals/` refs in `leadership_briefing_v1.0.qmd` with TODO placeholders
- Fixed `index.qmd` broken `demo.svg` reference
- Fixed `0005-dev-repo-promotion-workflow.qmd` broken COPILOT-INTEGRATION-LOG path

### Structured Sidebar Navigation
- Replaced minimal `_quarto.yml` navbar with full sidebar navigation (11 sections, 89 documents)
- Sections: Leadership, Architecture, Canon Specification, Compliance & FedRAMP, Adapters, Security & Trust, Phase 5 Operations, Deep Dives, Governance, ADRs & Reviews, Reference
- Added navbar dropdowns for Architecture, Compliance, Adapters, Governance
- Added `repo-url`, GitHub icon, and page footer
- Navy `#1B3A5C` navbar background matching Microsoft Learn brand

### Miscellaneous
- Added MIT LICENSE file (referenced by README.md)
- Repo Hygiene workflow now passing (0 broken links, down from 262)

---

## 2026-04-03 — Repository Cleanup

### Broken Link Fixes
- Fixed 13 broken `.md` cross-references in `.qmd` files → updated to `.qmd` extensions
- Affected files: `index.qmd`, `00_ControlPlaneArchitecture.qmd`, `02_CanonSpecification.qmd`, `20_AdapterContract.qmd`, `0005-dev-repo-promotion-workflow.qmd` (×2), `0004-final-migration-lint-dry-and-pilot-packaging.qmd` (×2)

### GFM Duplicate Removal
- Removed 13 leftover GFM duplicate files (`docs/*-gfm.qmd` variants)
- Repository reduced from 137 to 124 `.qmd` files — no content lost, only duplicates removed

### Workflow Cleanup
- Disabled 12 legacy/redundant GitHub Actions workflows (set to `workflow_dispatch` only with `# DEPRECATED` header)
  - `ai-security-audit.yml`, `canon-validation.yml`, `ci.yml`, `deploy.yml`, `drift-detection.yml`, `generate-artifacts.yml`, `generate-docs.yml`, `generate_artifacts.yml`, `lint.yml`, `render-and-insert-diagrams.yml`, `publish.yml`, `push-adapters-workflow.yml`
  - `rename-visuals.yml` annotated as deprecated (already `workflow_dispatch`)
- 9 active workflows remain: `build-docs.yml`, `pr-preview.yml`, `security-scan.yml`, `changelog.yml`, `verify-signatures.yml`, `repo-hygiene.yml`, `compliance-mapping.yml`, `crosswalk-regeneration.yml`, `validate-workflow-serialization.yml`

### Styled Reference Templates
- Replaced placeholder `data/docx-reference.docx` with styled Microsoft Learn template
  - Calibri font family, navy (#1B3A5C) headings, styled code blocks, table headers
  - Heading 1–4, Body Text, Code, Table Header, Table Cell, TOC, Block Quote, Footer styles
- Replaced placeholder `data/pptx-reference.pptx` with styled branded template
  - 16:9 aspect ratio, navy header bars, teal (#0078D4) accents
  - 5 slide layouts: Title Slide, Section Header, Title & Content, Two Content, Blank

### Wiki Expanded
- Expanded wiki from 16 to 25 pages across 5 sections
- Added Wave 2 pages: Control Planes, Zero Trust, Vendor Stack, OSCAL Mapping, Roadmap, Repo Structure, Contributing, Workflow Cleanup Guide, Governance & Drift Detection
- Reorganized sidebar navigation into structured sections

---

## 2026-04-03 — Initial Setup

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
