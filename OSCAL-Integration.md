# OSCAL Integration

How UIAO generates and uses OSCAL (Open Security Controls Assessment Language) artifacts for machine-readable compliance.

## What Is OSCAL?

OSCAL is a NIST-developed framework for expressing security controls, assessments, and plans in machine-readable formats (JSON, XML, YAML). UIAO uses OSCAL 1.0.0 to automate compliance documentation.

## OSCAL Artifacts

The [uiao-core](https://github.com/WhalerMike/uiao-core) repository generates three primary OSCAL artifacts:

| Artifact | Format | Description |
|----------|--------|-------------|
| **SSP Skeleton** | JSON | System Security Plan with inventory, metadata, and control implementation statements |
| **Component Definition** | JSON | OSCAL component definitions for all UIAO technologies (Entra ID, SD-WAN, Infoblox, etc.) |
| **POA&M Template** | JSON | Plan of Action and Milestones with active findings and telemetry integration |

### SSP Inventory

The SSP includes a system inventory mapping to core components:

| Inventory ID | Component | Vendor |
|-------------|-----------|--------|
| inv-entra-id | Microsoft Entra ID | Microsoft |
| inv-sentinel | Microsoft Sentinel | Microsoft |
| inv-cisco-sdwan | Cisco SD-WAN | Cisco |
| inv-infoblox-ddi | Infoblox DDI | Infoblox |

## Generation Pipeline

```
data/*.yml (YAML canon)
    │
    ├──→ uiao-core CLI: uiao generate-all
    │       │
    │       ├──→ OSCAL JSON (SSP, Component Def, POA&M)
    │       ├──→ Markdown documents
    │       ├──→ DOCX/PPTX exports
    │       └──→ CycloneDX SBOM
    │
    └──→ FedRAMP Rev 5 Moderate Baseline Profile
            (GSA fedramp-automation)
```

## YAML Data Sources for OSCAL

| YAML File | OSCAL Mapping |
|-----------|---------------|
| `data/parameters.yml` | OSCAL system configuration parameters (229 lines) |
| `data/inventory-items.yml` | System component inventory |
| `data/poam-findings.yml` | POA&M active findings |
| `data/monitoring-sources.yml` | Continuous monitoring telemetry sources |
| `data/ksi-mappings.yml` | Key Security Indicators → control mappings |
| `data/unified_compliance_matrix.yml` | Cross-pillar compliance evidence |

## Continuous Monitoring Integration

OSCAL POA&M entries are enriched with live telemetry:

| Signal | Source | Control |
|--------|--------|---------|
| `identity_anomaly` | Microsoft Sentinel | AC-2 |
| `mfa_bypass_attempt` | Microsoft Sentinel | IA-2 |
| `overlay_policy_violation` | Cisco SD-WAN | SC-7 |
| `drift_detected` | GitHub SCuBA | CM-6 |

Scripts in `uiao-core`:
- `generate_poam.py` — generates baseline POA&M from YAML data
- `update_poam_from_monitoring.py` — enriches POA&M with live telemetry

## FedRAMP Alignment

UIAO targets **FedRAMP Rev 5 Moderate** authorization:

- Baseline profile sourced from [GSA fedramp-automation](https://github.com/GSA/fedramp-automation)
- All OSCAL artifacts align to the Moderate baseline
- Impact level: Moderate (set in SSP metadata)

## Related

- [Compliance Mapping](Compliance-Mapping) — NIST and CISA crosswalks
- [Vendor Technology Stack](Vendor-Technology-Stack) — components in the SSP inventory
- [YAML Data Schemas](YAML-Data-Schemas) — OSCAL-related data files
