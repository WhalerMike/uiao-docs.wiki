# Control Planes

UIAO organizes its architecture into six control planes, each with distinct responsibilities, technologies, and compliance mappings. Source: `data/control-planes.yml` (292 lines).

## The Six Control Planes

### 1. Identity Control Plane (U)

> The foundation. All access decisions start with verified identity.

| Component | Function |
|-----------|----------|
| Entra ID | Cloud identity provider, SSO, MFA |
| ICAM | Governance backbone (NIST 800-63, OMB M-19-17) |
| Conditional Access | Risk-based, context-aware access policies |
| PIM | Privileged Identity Management (just-in-time admin access) |
| Lifecycle Automation | Joiner/mover/leaver identity workflows |

**NIST Controls**: IA-2 (MFA), IA-5 (Authenticator Management), AC-2 (Account Management)

### 2. Addressing Control Plane (I/A)

> Every device and service gets a deterministic, identity-bound address.

| Component | Function |
|-----------|----------|
| Infoblox IPAM | Authoritative IP address management |
| DNS | Deterministic name resolution |
| DHCP | Controlled, identity-correlated address assignment |

**NIST Controls**: CM-8 (System Component Inventory), AC-4 (Information Flow)

### 3. Overlay Control Plane (O)

> The encrypted fabric connecting all UIAO endpoints.

| Component | Function |
|-----------|----------|
| Cisco Catalyst SD-WAN | Routing, path selection, QoS |
| mTLS Tunnels | Certificate-anchored encrypted channels |
| Policy Routing | Identity-gated traffic steering |

**NIST Controls**: SC-7 (Boundary Protection), SC-8 (Transmission Confidentiality), AC-4 (Information Flow)

### 4. Telemetry Control Plane

> Real-time visibility into everything that happens.

| Component | Function |
|-----------|----------|
| Microsoft Sentinel | SIEM — log aggregation, threat detection |
| Azure Monitor | Metrics, alerts, diagnostics |
| Splunk | Security analytics, correlation |
| INR | Intelligent Network Routing telemetry |

**NIST Controls**: AU-6 (Audit Review), SI-4 (System Monitoring), CA-7 (Continuous Monitoring)

### 5. Management Plane

> Day-to-day operational control and device governance.

| Component | Function |
|-----------|----------|
| ServiceNow | ITSM — CMDB, change management, incident response |
| Microsoft Intune | MDM — device health, compliance, patch management |

**NIST Controls**: CM-2 (Baseline Configuration), CM-6 (Configuration Settings), IR-4 (Incident Handling)

### 6. Governance Plane

> Policy enforcement, compliance verification, and the governance loop.

| Component | Function |
|-----------|----------|
| Policy Engine | Automated policy evaluation and enforcement |
| Drift Detection | Continuous comparison against approved baseline |
| Compliance Loop | SCuBA + GitHub Actions → ServiceNow → remediation |

**NIST Controls**: CA-7 (Continuous Monitoring), PL-2 (Security Plans), RA-5 (Vulnerability Scanning)

## How They Interact

```
User authenticates (Identity)
    │
    ▼
Device gets deterministic IP (Addressing)
    │
    ▼
Traffic routed through encrypted overlay (Overlay)
    │
    ▼
All actions observed in real time (Telemetry)
    │
    ▼
Policies enforced, drift detected (Management + Governance)
```

Every "conversation" (UIAO's atomic unit) traverses all six planes. Identity is always verified first, then addressing, then overlay access is granted, then telemetry records everything, and governance ensures compliance.

## Related

- [Project Overview](Project-Overview) — high-level architecture
- [Vendor Technology Stack](Vendor-Technology-Stack) — technology by control plane
- [Compliance Mapping](Compliance-Mapping) — control-to-framework mapping
- [Glossary](Glossary) — control plane definitions
