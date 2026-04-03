# Vendor Technology Stack

The core technology partners and their roles in the UIAO architecture. Source: `data/vendor-stack.yml` (251 lines).

## Core Technology Partners

### Microsoft

| Product | UIAO Role | Control Plane |
|---------|-----------|---------------|
| **Entra ID** | Identity control plane — authentication, Conditional Access, PIM, lifecycle automation | Identity (U) |
| **Intune** | Device management — health enforcement, encryption policies, compliance certificates | Management |
| **Sentinel** | SIEM — continuous monitoring, threat detection, POA&M integration | Telemetry |
| **Azure Monitor** | Observability — metrics, logs, alerts | Telemetry |

### Cisco

| Product | UIAO Role | Control Plane |
|---------|-----------|---------------|
| **Catalyst SD-WAN** | Routing control plane — overlay fabric, mTLS tunnels, policy-based routing | Overlay (O) |
| **ISE** | Network access control — 802.1X, device profiling, segmentation | Identity (U) |

### Infoblox

| Product | UIAO Role | Control Plane |
|---------|-----------|---------------|
| **IPAM/DDI** | Authoritative IP address management — deterministic addressing, DNS, DHCP | Addressing (I/A) |

### ServiceNow

| Product | UIAO Role | Control Plane |
|---------|-----------|---------------|
| **ITSM** | Governance hub — drift alerts, incident handling (IR-4), change management, CMDB | Governance |

### Splunk

| Product | UIAO Role | Control Plane |
|---------|-----------|---------------|
| **SIEM/SOAR** | Security telemetry — log aggregation, correlation, automated response | Telemetry |

## Control Plane Mapping

```
Identity (U)          Addressing (I/A)      Overlay (O)
├── Entra ID          ├── Infoblox IPAM     ├── Cisco SD-WAN
├── Cisco ISE         └── DNS/DHCP          └── mTLS Tunnels
├── Conditional Access
└── PIM

Telemetry             Management            Governance
├── Sentinel          ├── ServiceNow        ├── Policy Engine
├── Azure Monitor     └── Intune            ├── Drift Detection
└── Splunk                                  └── Compliance Loop
```

## Compliance Alignment by Vendor

| Vendor | NIST Controls | CISA ZT Pillar |
|--------|--------------|----------------|
| Microsoft Intune | AC-19, CM-8 | Identity, Device |
| ServiceNow | CA-7, IR-4 | Automation & Orchestration |
| Cisco SD-WAN | AC-4, SC-8 | Network / Environment |
| Entra ID | IA-2, IA-5 | Identity |
| Infoblox | AC-4 (addressing) | Network / Environment |

## Related Data Files

| File | Content |
|------|---------|
| `data/vendor-stack.yml` | Full vendor definitions and roles |
| `data/core-stack.yml` | Core stack topology |
| `data/management-stack.yml` | ServiceNow + Intune control definitions |
| `data/inventory-items.yml` | System inventory by vendor |
| `data/overlay-config.yml` | Overlay vendor configuration |
| `data/monitoring-sources.yml` | Telemetry sources by vendor |

## Related

- [Project Overview](Project-Overview) — architectural context
- [Compliance Mapping](Compliance-Mapping) — vendor-to-control mapping
- [Working with Adapters](Working-with-Adapters) — how vendors integrate via adapters
