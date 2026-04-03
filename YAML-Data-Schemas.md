# YAML Data Schemas

The `data/` directory is the single source of truth for the UIAO documentation system. All 30 YAML files feed into Quarto-rendered documents, CI/CD validation, and OSCAL generation.

## Schema Inventory

### Program and Architecture

| File | Lines | Description |
|------|-------|-------------|
| `program.yml` | 235 | Program metadata — name, acronym, version, vision, technologies, control planes |
| `control-planes.yml` | 292 | Control Plane Architecture — identity, addressing, overlay, telemetry, management |
| `canon-spec.yml` | 167 | UIAO Canon Specification data |
| `core-stack.yml` | 10 | Core stack definition for diagram generation |
| `seven-layer-model.yml` | 26 | Seven-layer architectural model data |

### Documentation and Governance

| File | Lines | Description |
|------|-------|-------------|
| `style-guide.yml` | 287 | Machine-readable style rules (v1.1) — voice, tone, formatting, diagrams, security, no-hallucination |
| `document-skeleton.yml` | 332 | Canonical document structure templates (including `technical_specification` variant) |
| `format-decision-matrix.yml` | 129 | 9 use cases × 5 documentation families — when to use which style |
| `quarto-frontmatter.yml` | 93 | Quarto frontmatter mapping for UIAO documents |
| `diagrams.yml` | 273 | Diagram library — all diagrams with metadata, pipeline assignment, output paths |

### Compliance and Security

| File | Lines | Description |
|------|-------|-------------|
| `fedramp-20x.yml` | 61 | FedRAMP 20x program data |
| `crosswalk-index.yml` | 213 | Crosswalk index and directory structure |
| `ksi-mappings.yml` | 60 | Key Security Indicator mappings |
| `nist_crosswalk.yml` | 28 | NIST 800-53 control crosswalk (Intune, ServiceNow, Cisco SD-WAN) |
| `cisa_zt_mapping.yml` | 35 | CISA Zero Trust maturity mapping |
| `unified_compliance_matrix.yml` | 35 | Unified compliance matrix across all pillars |
| `parameters.yml` | 229 | OSCAL-aligned system configuration parameters |
| `poam-findings.yml` | 25 | Plan of Action and Milestones findings |
| `monitoring-sources.yml` | 21 | Telemetry sources for continuous monitoring |

### Vendor and Infrastructure

| File | Lines | Description |
|------|-------|-------------|
| `vendor-stack.yml` | 251 | Core technology partners — Microsoft, Cisco, Infoblox, etc. |
| `management-stack.yml` | 175 | ServiceNow and Intune control definitions |
| `inventory-items.yml` | 50 | System inventory items from core stack |
| `overlay-config.yml` | 11 | Vendor overlay configuration |
| `trust_chain.yml` | 12 | Cryptographic trust chain data |
| `perimeter_collapse.yml` | 19 | TIC 2.2 → TIC 3.0 perimeter collapse data |

### Planning and Reporting

| File | Lines | Description |
|------|-------|-------------|
| `roadmap.yml` | 254 | TIC 3.0 roadmap and modernization timeline |
| `project-plans.yml` | 344 | Project plans and milestones |
| `leadership-briefing.yml` | 233 | Structured slide deck data for leadership briefings |
| `appendices.yml` | 577 | Document appendices |
| `atlas-appendices.yml` | 77 | Modernization Atlas appendices (schema-validated) |

## How YAML Feeds Into Documents

```
data/*.yml (source of truth)
    │
    ├──→ docs/*.qmd (reference YAML data)
    │       │
    │       └──→ Quarto render → HTML / DOCX / PPTX
    │
    ├──→ CI workflows (validate structure)
    │
    └──→ OSCAL generators (uiao-core)
```

## YAML Canon Rules

From `FORMAT-CANON.md`:

- **Indentation**: 2 spaces. Never tabs.
- **Key naming**: `snake_case` only
- **String quoting**: Double-quoted for special characters, UUIDs, URLs
- **Lists**: Block sequence style (`- item`)
- **Booleans**: `true` / `false` (lowercase)
- **Nulls**: `null` (never `~`)
- **Trailing newline**: Every file must end with one
- **Do not reformat** files you were not tasked to modify

## Related

- [Style Guide Summary](Style-Guide-Summary) — references `style-guide.yml`
- [Format Decision Matrix](Format-Decision-Matrix) — references `format-decision-matrix.yml`
- [Compliance Mapping](Compliance-Mapping) — references compliance YAML files
