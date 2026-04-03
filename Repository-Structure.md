# Repository Structure

Directory layout and key files for the `uiao-docs` repository. For the ownership policy — which repo holds what — see [Repository Ownership & SSOT Policy](Repository-Ownership-and-SSOT-Policy).

## Top-Level Layout

```
uiao-docs/
├── _quarto.yml                  # Quarto project configuration (navigation, format settings)
├── .gitignore
├── .github/
│   └── workflows/               # 5 active + 16 disabled CI/CD workflow files
├── data/                        # YAML data schemas (30 files)
├── docs/                        # All .qmd source files (124 documents)
│   ├── index.qmd                # Site home page
│   ├── 00-20_*.qmd              # Core architecture documents (numbered)
│   ├── 0001-0005_*.qmd          # Architecture Decision Records
│   ├── PHASE5_*.qmd             # Phase 5 operational documents
│   ├── STYLE-GUIDE.qmd          # Style guide (human-readable)
│   ├── FORMAT-CANON.qmd         # Format authority chain
│   ├── DIAGRAM-STANDARDS.qmd    # Diagram rendering standards
│   ├── adapters/                # Adapter subsystem documents
│   ├── adr/                     # ADR directory
│   ├── appendix/                # Appendices
│   ├── architecture/            # Architecture deep-dives
│   ├── governance/              # Governance policies and templates
│   ├── images/                  # PlantUML diagrams, Gemini-generated images
│   ├── onboarding/              # New contributor onboarding
│   ├── patterns/                # Reusable design patterns
│   └── user-guides/             # End-user documentation
├── scripts/
│   ├── check_links.py           # Validates internal documentation links
│   └── validate_directory.py    # Validates expected directory structure
└── _site/                       # Rendered output (git-ignored)
```

## Key Files

| File | Purpose |
|------|---------|
| `_quarto.yml` | Quarto project config — output type, navbar structure, format settings, sidebar navigation |
| `data/style-guide.yml` | Machine-readable style rules (v1.1) |
| `data/document-skeleton.yml` | Canonical document templates |
| `data/program.yml` | Program metadata — name, vision, technologies |
| `data/format-decision-matrix.yml` | Documentation format decision guide |
| `data/docx-reference.docx` | Word style reference template |
| `data/pptx-reference.pptx` | PowerPoint style reference template |
| `docs/FORMAT-CANON.qmd` | Format authority hierarchy |

## The `data/` Directory

The 30 YAML files in `data/` are the source of truth for machine-readable schema data in `uiao-docs`. Documents in `docs/` reference this data; they do not duplicate it. See [YAML Data Schemas](YAML-Data-Schemas) for the full inventory.

Categories:
- **Program & Architecture**: `program.yml`, `control-planes.yml`, `canon-spec.yml`
- **Documentation & Governance**: `style-guide.yml`, `document-skeleton.yml`, `format-decision-matrix.yml`
- **Compliance**: `fedramp-20x.yml`, `nist_crosswalk.yml`, `cisa_zt_mapping.yml`, `unified_compliance_matrix.yml`
- **Vendor & Infrastructure**: `vendor-stack.yml`, `management-stack.yml`, `inventory-items.yml`
- **Planning**: `roadmap.yml`, `project-plans.yml`, `leadership-briefing.yml`

## The `docs/` Directory

### Numbered Architecture Documents (00–20)

| Number | Topic |
|--------|-------|
| 00 | Core Principles, Control Plane Architecture |
| 01 | Unified Architecture |
| 02 | Canon Specification |
| 03 | FedRAMP Crosswalk |
| 04 | FedRAMP Phase 2 Summary |
| 05 | Management Stack |
| 06 | Program Vision |
| 07 | Leadership Briefing |
| 08 | Modernization Timeline |
| 09 | Crosswalk Index |
| 10 | Directory Structure |
| 11 | Glossary and Definitions |
| 12 | AI Security Principles |
| 13 | FIMF Adapter Registry |
| 14 | TIC 3.0 F5 Retirement Roadmap |
| 15 | Provenance Profile |
| 16 | Drift Detection Standard |
| 17 | Consent Envelope |
| 18 | Claim Catalog |
| 19 | Reconciliation Model |
| 20 | Adapter Contract |

### GFM Variants

Many documents have a `-gfm` variant (e.g., `01_UnifiedArchitecture-gfm.qmd`). These produce GitHub-Flavored Markdown output alongside the HTML version. The `-gfm` variants are included in the 124 file count.

## Navigation Structure

The sidebar navigation for the rendered site is defined in `_quarto.yml` under the `website.sidebar` key. Do not manually maintain a separate navigation list — `_quarto.yml` is the authority. If you add a new `.qmd` file, add it to the appropriate sidebar section in `_quarto.yml`.

## Workflow Files

See [CI/CD Pipeline](CI-CD-Pipeline) for the full workflow reference. Summary:
- **Active (5)**: `build-docs.yml`, `pr-preview.yml`, `changelog.yml`, `repo-hygiene.yml`, `verify-signatures.yml`
- **Disabled (16)**: Pre-Quarto and redundant workflows, retained for reference with `workflow_dispatch` triggers only

## Related

- [Repository Ownership & SSOT Policy](Repository-Ownership-and-SSOT-Policy) — who owns what
- [YAML Data Schemas](YAML-Data-Schemas) — `data/` file inventory
- [CI/CD Pipeline](CI-CD-Pipeline) — workflow details
- [Getting Started](Getting-Started) — clone and first render
