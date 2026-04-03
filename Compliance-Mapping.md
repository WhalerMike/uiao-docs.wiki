# Compliance Mapping

How UIAO architecture maps to federal compliance frameworks. Source data: `data/unified_compliance_matrix.yml`, `data/nist_crosswalk.yml`, `data/cisa_zt_mapping.yml`.

## Unified Compliance Matrix

| UIAO Pillar | CISA ZT Pillar | Maturity Level | NIST Controls | Impact |
|-------------|---------------|----------------|---------------|--------|
| **U (Identity)** | Identity | Advanced | IA-2, IA-5, AC-19 | Phishing-resistant MFA and deterministic Identity-to-IP binding via Entra ID and Infoblox |
| **O (Overlay)** | Network / Environment | Optimal | SC-7, SC-8, AC-4 | Cryptographically secured overlay fabric with US-only geography enforcement |
| **Governance** | Automation & Orchestration | Optimal | CA-7, CM-6, IR-4 | Real-time drift detection and automated remediation via ServiceNow and GitHub SCuBA |
| **Architecture** | Network / Environment | Advanced | AC-4, SC-38 | Collapses legacy TIC 2.2 silos into software-defined, identity-centric perimeter |
| **Trust Chain** | Device / Identity | Optimal | SC-8, IA-3 | Anchors device and user trust to GSA Federal Root CA with end-to-end channel binding |

## NIST 800-53 Rev 5 Control Crosswalk

### Microsoft Intune — Identity Pillar (U)

| Control ID | Control Name | Implementation |
|-----------|-------------|----------------|
| AC-19 | Access Control for Mobile Devices | Enforces device health/encryption before issuing UIAO Identity Certificates |
| CM-8 | System Component Inventory | Automated real-time hardware/software inventory for all UIAO-joined endpoints |

### ServiceNow — Governance

| Control ID | Control Name | Implementation |
|-----------|-------------|----------------|
| CA-7 | Continuous Monitoring | Centralized hub for SCuBA and GitHub Action telemetry; triggers automated drift alerts |
| IR-4 | Incident Handling | Automated ticket creation for Cisco SD-WAN overlay policy violations or unauthorized IP attempts |

### Cisco Catalyst SD-WAN — Overlay Pillar (O)

| Control ID | Control Name | Implementation |
|-----------|-------------|----------------|
| AC-4 | Information Flow Enforcement | Verified Identity (U) and Deterministic IP (A) gate all overlay fabric entry |
| SC-8 | Transmission Confidentiality/Integrity | mTLS-secured overlay tunnels anchored to Federal Root CA certificate chain |

## CISA Zero Trust Maturity Mapping

| Visual ID | CISA Pillar | Maturity | Milestone | Controls |
|-----------|------------|----------|-----------|----------|
| V1 | Identity | Advanced | Automated identity-to-device mapping and risk-based authentication via Entra ID/FIDO2 | IA-2, IA-5 |
| V2 | Network / Environment | Optimal | Fully encrypted US-only overlay with real-time telemetry-driven path selection (INR) | SC-7, SC-8 |
| V3 | Automation & Orchestration | Optimal | Dynamic governance loop (ServiceNow/Intune) with real-time drift response and continuous monitoring | CA-7, CM-6 |
| V4 | Network / Environment | Advanced | Migration from static TIC 2.2 hardware silos to identity-centric, software-defined perimeters | AC-4, SC-38 |
| V5 | Device / Identity | Optimal | Cryptographically proven trust chain anchored to GSA Federal Root CA using mTLS/Certificate-based access | SC-8, IA-3 |

## OSCAL Artifacts

The [uiao-core](https://github.com/WhalerMike/uiao-core) repository generates machine-readable compliance artifacts in OSCAL 1.0.0 format:

| Artifact | Description |
|----------|-------------|
| SSP Skeleton | System Security Plan with inventory, metadata, and control implementation statements |
| Component Definition | OSCAL component definitions for all UIAO technologies |
| POA&M Template | Plan of Action and Milestones with active findings and telemetry integration |

## Compliance YAML Data Files

| File | Content |
|------|---------|
| `data/unified_compliance_matrix.yml` | Cross-pillar compliance matrix (shown above) |
| `data/nist_crosswalk.yml` | NIST 800-53 control mappings by component |
| `data/cisa_zt_mapping.yml` | CISA Zero Trust maturity milestone mapping |
| `data/fedramp-20x.yml` | FedRAMP 20x program data |
| `data/ksi-mappings.yml` | Key Security Indicator definitions |
| `data/monitoring-sources.yml` | Telemetry sources feeding continuous monitoring |
| `data/parameters.yml` | OSCAL-aligned system configuration parameters |

## Related

- [Project Overview](Project-Overview) — what UIAO is and why compliance matters
- [Glossary](Glossary) — compliance terminology definitions
- [YAML Data Schemas](YAML-Data-Schemas) — all data source files
