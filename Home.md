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
- **Architecture explainers** for Zero Trust, control planes, and the vendor stack
- **Governance** standards, compliance mappings, and drift detection
- **Onboarding** for new team members and contributors
- **Troubleshooting** common build, render, and CI/CD issues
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

### Getting Started
- [Getting Started](Getting-Started) — local setup, clone, first render
- [Rendering Locally](Rendering-Locally) — HTML, DOCX, PPTX render workflows
- [Adding a New Document](Adding-a-New-Document) — create `.qmd` files with correct frontmatter
- [Contributing Guidelines](Contributing-Guidelines) — branch workflow, commit conventions, PR process
- [Repository Structure](Repository-Structure) — detailed map of every directory and key file

### Architecture
- [Project Overview](Project-Overview) — non-technical summary of UIAO
- [Control Planes](Control-Planes) — the six planes: Identity, Addressing, Overlay, Telemetry, Management, Governance
- [Zero Trust Architecture](Zero-Trust-Architecture) — CISA ZT maturity, trust chain, perimeter collapse
- [Vendor Technology Stack](Vendor-Technology-Stack) — Microsoft, Cisco, Infoblox, ServiceNow, Splunk
- [Working with Adapters](Working-with-Adapters) — adapter subsystem guide

### Governance and Compliance
- [Style Guide Summary](Style-Guide-Summary) — tone, formatting, frozen definitions
- [Format Decision Matrix](Format-Decision-Matrix) — when to use which documentation style
- [Diagram Standards](Diagram-Standards) — PlantUML and Gemini conventions
- [Compliance Mapping](Compliance-Mapping) — FedRAMP, NIST, CISA Zero Trust crosswalks
- [OSCAL Integration](OSCAL-Integration) — machine-readable compliance artifacts
- [Governance and Drift Detection](Governance-and-Drift-Detection) — the governance loop, KSIs, remediation

### Reference
- [Glossary](Glossary) — canonical UIAO terminology
- [YAML Data Schemas](YAML-Data-Schemas) — all 30 YAML data files inventoried
- [Architecture Decision Records](Architecture-Decision-Records) — ADR index and template
- [Modernization Roadmap](Modernization-Roadmap) — TIC 3.0 phases and Phase 5 operations

### Operations
- [CI/CD Pipeline](CI-CD-Pipeline) — all 25 workflows cataloged
- [Workflow Cleanup Guide](Workflow-Cleanup-Guide) — legacy workflow audit and recommendations
- [Troubleshooting](Troubleshooting) — common errors and fixes
- [Meeting Notes](Meeting-Notes) — working-group decisions log
- [Changelog](Changelog) — documentation milestones
