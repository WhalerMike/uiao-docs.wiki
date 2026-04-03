# Format Decision Matrix

When to use which documentation style. Source: `data/format-decision-matrix.yml` v1.0.

## Documentation Families

UIAO documentation draws from five established documentation traditions:

| Family | Domain | Strengths |
|--------|--------|-----------|
| **Cisco Press** | Teaching | Narrative explanations, real-world examples, scenario walkthroughs |
| **Microsoft Learn** | Instruction | Modular tasks, product guidance, how-to procedures |
| **NIST 800** | Compliance | Controls, risk frameworks, federal standards |
| **RFCs** | Protocol | Protocol bindings, MUST/SHOULD/MAY language, ASCII diagrams |
| **UIAO Canon** | Governance-Grade Unification | Federated modernization, adapter contracts, deterministic output, provenance-first, drift-resistant |

## UIAO Canon Unique Strengths

The UIAO Canon documentation style combines elements from all four traditional families while adding:

- **Federated modernization** — documents span organizational boundaries
- **Governance cores** — every document traces to a governance authority
- **Adapter contracts** — standardized integration interfaces
- **Deterministic** — same input always produces same output
- **Provenance first** — every claim traces to a source
- **Claims not copies** — reference, never duplicate
- **Drift resistant** — built-in detection for configuration drift
- **Cross-sector integration** — works across identity, network, compliance, and telemetry domains
- **Appendix ready** — structured for machine-generated appendices

## Decision Guide

Use this table to choose the right style for your document:

| Document Type | Primary Style | Secondary Style | Example |
|--------------|---------------|-----------------|---------|
| Architecture overview | UIAO Canon | Cisco Press (narrative) | `01_UnifiedArchitecture.qmd` |
| How-to / setup guide | Microsoft Learn | — | `user-guides/README.qmd` |
| Compliance crosswalk | NIST 800 | UIAO Canon (governance) | `03_FedRAMP20x_Crosswalk.qmd` |
| Adapter specification | UIAO Canon | RFC (contract language) | `adapters/adapter-contract.qmd` |
| Executive briefing | Cisco Press | UIAO Canon (provenance) | `07_LeadershipBriefing.qmd` |
| ADR | RFC | — | `adr/0001-package-restructure.qmd` |
| Technical spec | UIAO Canon | NIST 800 (controls) | `governance/technical-spec-template.qmd` |
| Governance policy | UIAO Canon | NIST 800 | `governance/doc-separation-governance.qmd` |
| Glossary / reference | Microsoft Learn | — | `11_GlossaryAndDefinitions.qmd` |

## Output Formats

| Format | Use Case | Audience |
|--------|----------|----------|
| **HTML** (GitHub Pages) | Primary consumption, navigation, search | All stakeholders |
| **DOCX** (Word) | Formal deliverables, reviews, approvals | Leadership, compliance reviewers |
| **PPTX** (PowerPoint) | Briefings, presentations | Executives, stakeholders |
| **GFM** (GitHub Markdown) | GitHub-native rendering, README files | Developers |

## Related

- [Style Guide Summary](Style-Guide-Summary) — writing and formatting rules
- [YAML Data Schemas](YAML-Data-Schemas) — the `format-decision-matrix.yml` source
- [Adding a New Document](Adding-a-New-Document) — choosing the right style for your doc
