# Governance and Drift Detection

How UIAO detects, scores, and remediates configuration drift — the governance loop that keeps the architecture compliant.

## What Is Drift?

Drift is any deviation from the approved baseline configuration. In UIAO, drift can occur in:

- **Identity**: Unauthorized Conditional Access policy changes, expired certifications
- **Addressing**: Rogue DHCP assignments, unregistered IPs in the overlay
- **Overlay**: Unapproved SD-WAN policy modifications, tunnel misconfigurations
- **Telemetry**: Monitoring gaps, disconnected data sources
- **Compliance**: Controls falling out of implementation, evidence gaps

## The Governance Loop

```
Baseline (YAML canon + approved configs)
    │
    ▼
Continuous Monitoring (Sentinel, SCuBA, GitHub Actions)
    │
    ▼
Drift Detected? ──No──→ (continue monitoring)
    │
    Yes
    │
    ▼
Score and Classify (KSI evaluation)
    │
    ▼
Alert (ServiceNow ticket created)
    │
    ▼
Remediate (automated or manual)
    │
    ▼
Verify (re-scan against baseline)
    │
    ▼
Update Baseline (if approved change)
```

## Drift Detection Sources

| Source | What It Monitors | Integration |
|--------|-----------------|-------------|
| Microsoft Sentinel | Identity anomalies, MFA bypasses, policy violations | SIEM → ServiceNow |
| GitHub SCuBA | Cloud application security configurations | GitHub Actions → ServiceNow |
| Cisco SD-WAN | Overlay policy compliance, tunnel integrity | SD-WAN telemetry → Sentinel |
| Infoblox | Unauthorized IP assignments, DNS anomalies | IPAM logs → Sentinel |
| `drift-detection.yml` | Repository configuration drift | Weekly cron (Mon 06:00 UTC) |

## Key Security Indicators (KSIs)

KSIs are measurable metrics that feed drift scoring. Source: `data/ksi-mappings.yml`.

KSIs map to NIST controls and provide quantitative evidence for:
- Continuous monitoring (CA-7)
- Configuration management (CM-6)
- Incident response readiness (IR-4)
- Access control effectiveness (AC-2)

## Phase 5: Runtime Drift Model

The Phase 5 Runtime Drift Model (`PHASE5_RuntimeDriftModel.qmd`) defines the steady-state drift management framework:

- Drift scoring methodology
- Severity classification (Critical / High / Medium / Low)
- Automated remediation playbooks
- Escalation procedures
- Drift trend analysis and reporting

## Phase 5: Continuous Compliance Engine

The Continuous Compliance Engine (`PHASE5_ContinuousComplianceEngine.qmd`) automates:

- Evidence collection from all telemetry sources
- Control implementation verification
- POA&M status tracking
- Compliance posture scoring
- Audit readiness reporting

## ServiceNow Integration

ServiceNow serves as the governance hub:

| Function | Trigger | Output |
|----------|---------|--------|
| Drift alert | Sentinel detection or SCuBA scan | ServiceNow incident ticket |
| Incident handling | Overlay policy violation (IR-4) | Automated triage + assignment |
| Change management | Baseline modification request | CAB review → approved/rejected |
| Compliance evidence | Scheduled audit collection | Evidence package for assessors |

## Related

- [Control Planes](Control-Planes) — governance plane details
- [Compliance Mapping](Compliance-Mapping) — NIST control alignment
- [Modernization Roadmap](Modernization-Roadmap) — Phase 5 operational docs
- [Vendor Technology Stack](Vendor-Technology-Stack) — ServiceNow, Sentinel roles
