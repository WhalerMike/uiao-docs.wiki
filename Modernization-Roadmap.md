# Modernization Roadmap

The UIAO modernization roadmap tracks the transition from legacy TIC 2.0 infrastructure to a fully modernized, identity-driven architecture. Source: `data/roadmap.yml`.

## Workstreams

| ID | Workstream | Technology |
|----|-----------|------------|
| A | Identity | Entra ID + ICAM |
| B | Network | Cisco Catalyst SD-WAN |
| C | Addressing | Infoblox IPAM |
| D | Telemetry + Location Services | Splunk, Azure Monitor, INR |

## TIC 3.0 Phases

### Phase 0 — Current State (TIC 2.0)
- Centralized hairpin architecture
- AD-centric identity (no modern IAM)
- Fragmented IPAM across sites
- No Intelligent Network Routing
- Limited telemetry and visibility

### Phase 1 — Foundations
- **Identity**: Entra ID baseline deployment, Conditional Access baseline policies
- **Network**: SD-WAN pilot at select branch sites, DIA pilot for cloud access
- **Addressing**: IPAM consolidation planning

### Phase 2 — Integration
- Identity-to-network binding (Entra ID → SD-WAN policy)
- Deterministic addressing rollout
- Telemetry pipeline activation
- Continuous monitoring baseline (CA-7)

### Phase 3 — Optimization
- Full overlay deployment across all sites
- Advanced Conditional Access (risk-based, device compliance)
- Real-time drift detection and automated remediation
- Executive dashboard activation

### Phase 4 — Maturity
- FedRAMP continuous authorization readiness
- Zero Trust maturity: Advanced → Optimal across pillars
- Complete TIC 3.0 compliance (Cloud + Branch use cases)
- Knowledge transfer and operational handover

### Phase 5 — Continuous Operations
Eight workstreams for sustained operations (see [Phase 5 Details](#phase-5-details) below).

## Phase 5 Details

Phase 5 documents define the steady-state operational model:

| Document | Focus Area |
|----------|-----------|
| [Compliance Continuity](https://whalermike.github.io/uiao-docs/docs/PHASE5_ComplianceContinuity.html) | Sustained FedRAMP/NIST compliance posture |
| [Continuous Compliance Engine](https://whalermike.github.io/uiao-docs/docs/PHASE5_ContinuousComplianceEngine.html) | Automated compliance verification pipeline |
| [Executive Dashboard](https://whalermike.github.io/uiao-docs/docs/PHASE5_ExecutiveDashboard.html) | Leadership visibility into operational metrics |
| [Incident Response Integration](https://whalermike.github.io/uiao-docs/docs/PHASE5_IncidentResponseIntegration.html) | ServiceNow + SIEM incident handling automation |
| [Knowledge Transfer](https://whalermike.github.io/uiao-docs/docs/PHASE5_KnowledgeTransfer.html) | Team enablement and documentation handover |
| [Operational Governance](https://whalermike.github.io/uiao-docs/docs/PHASE5_OperationalGovernance.html) | Day-to-day governance processes and escalation |
| [Runtime Drift Model](https://whalermike.github.io/uiao-docs/docs/PHASE5_RuntimeDriftModel.html) | Drift detection, scoring, and response framework |
| [Telemetry Evidence Map](https://whalermike.github.io/uiao-docs/docs/PHASE5_TelemetryEvidenceMap.html) | Telemetry-to-evidence mapping for audit readiness |

## Related

- [Project Overview](Project-Overview) — program context
- [Compliance Mapping](Compliance-Mapping) — framework alignment
- [Glossary](Glossary) — TIC 3.0 and related terminology
