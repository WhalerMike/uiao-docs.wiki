# Repository Structure

Detailed map of the `uiao-docs` repository. Understanding the structure is essential for navigating the codebase and contributing effectively.

## Top-Level Layout

```
uiao-docs/
├── _quarto.yml                  # Quarto project configuration
├── .gitignore                   # Git ignore rules
├── .github/
│   └── workflows/               # 25 CI/CD workflow files
├── data/                        # YAML data schemas (30 files — single source of truth)
├── docs/                        # All .qmd source files (132+ documents)
│   ├── index.qmd                # Home page
│   ├── 00-19_*.qmd              # Core architecture documents (numbered)
│   ├── 0001-0005_*.qmd          # Architecture Decision Records
│   ├── PHASE5_*.qmd             # Phase 5 operational documents
│   ├── STYLE-GUIDE.qmd          # Style guide (human-readable)
│   ├── FORMAT-CANON.qmd         # Format authority chain
│   ├── DIAGRAM-STANDARDS.qmd    # Diagram rendering standards
│   ├── adapters/                # Adapter subsystem (6 docs)
│   ├── adr/                     # ADR directory (duplicate of root-level ADRs)
│   ├── appendix/                # Appendices
│   ├── architecture/            # Architecture deep-dives
│   ├── governance/              # Governance policies and templates
│   ├── images/                  # PlantUML diagrams, generated images
│   ├── onboarding/              # New contributor onboarding
│   ├── patterns/                # Reusable design patterns
│   └── user-guides/             # End-user documentation
├── scripts/                     # Utility scripts
│   ├── check_links.py           # Validates internal documentation links
│   └── validate_directory.py    # Validates expected directory structure
└── _site/                       # Rendered output (git-ignored)
```

## Key Files

| File | Purpose |
|------|---------|
| `_quarto.yml` | Quarto project config — type, render targets, navbar, format settings |
| `data/style-guide.yml` | Machine-readable style rules (v1.1) |
| `data/document-skeleton.yml` | Canonical document templates |
| `data/program.yml` | Program metadata — name, vision, technologies |
| `data/format-decision-matrix.yml` | Documentation style decision guide |
| `data/docx-reference.docx` | Word style template (placeholder — needs replacement) |
| `data/pptx-reference.pptx` | PowerPoint style template (placeholder — needs replacement) |
| `docs/FORMAT-CANON.qmd` | Format authority hierarchy |

## The `data/` Directory

The 30 YAML files in `data/` are the **single source of truth**. Documents in `docs/` reference this data; they never duplicate it. See [YAML Data Schemas](YAML-Data-Schemas) for the full inventory.

Categories:
- **Program & Architecture**: `program.yml`, `control-planes.yml`, `canon-spec.yml`
- **Documentation & Governance**: `style-guide.yml`, `document-skeleton.yml`, `format-decision-matrix.yml`
- **Compliance**: `fedramp-20x.yml`, `nist_crosswalk.yml`, `cisa_zt_mapping.yml`, `unified_compliance_matrix.yml`
- **Vendor & Infrastructure**: `vendor-stack.yml`, `management-stack.yml`, `inventory-items.yml`
- **Planning**: `roadmap.yml`, `project-plans.yml`, `leadership-briefing.yml`

## The `docs/` Directory

### Numbered Architecture Documents (00-19)

These are the core architecture specification documents:

| Range | Topic |
|-------|-------|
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

Many documents have a `-gfm` variant (e.g., `01_UnifiedArchitecture-gfm.qmd`). These produce GitHub-Flavored Markdown output alongside the HTML version.

## Workflow Organization

See [CI/CD Pipeline](CI-CD-Pipeline) for the full workflow inventory. Key categories:
- **Build**: `build-docs.yml` (primary), `pr-preview.yml`
- **Validation**: `canon-validation.yml`, `ci.yml`, `lint.yml`
- **Security**: `ai-security-audit.yml`, `security-scan.yml`
- **Generation**: `generate-docs.yml`, `render-and-insert-diagrams.yml`
- **Legacy/Disabled**: `deploy-docs.yml`, `docs.yml`

## Related

- [Getting Started](Getting-Started) — clone and first render
- [YAML Data Schemas](YAML-Data-Schemas) — `data/` file inventory
- [CI/CD Pipeline](CI-CD-Pipeline) — workflow details
