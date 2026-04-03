# Zero Trust Architecture

How UIAO implements Zero Trust principles aligned with CISA's Zero Trust Maturity Model and NIST SP 800-207.

## UIAO's Zero Trust Approach

UIAO doesn't bolt Zero Trust onto existing infrastructure — it **is** a Zero Trust architecture by design. Every layer enforces the principle: *never trust, always verify*.

| Zero Trust Tenet | UIAO Implementation |
|-----------------|---------------------|
| Verify explicitly | Every access request evaluated by Conditional Access (identity, device, location, risk) |
| Use least privilege | PIM for admin access (just-in-time, time-bound), role-based Conditional Access |
| Assume breach | Overlay segmentation, continuous telemetry, automated incident response |

## CISA Zero Trust Maturity Model Alignment

UIAO maps to all five CISA pillars:

| CISA Pillar | UIAO Maturity | Key Milestone |
|-------------|---------------|---------------|
| **Identity** | Advanced | Automated identity-to-device mapping, risk-based auth via Entra ID/FIDO2 |
| **Device** | Optimal | Cryptographic trust chain anchored to GSA Federal Root CA, mTLS |
| **Network / Environment** | Optimal | Fully encrypted US-only overlay with real-time telemetry-driven path selection |
| **Application / Workload** | Advanced | Identity-gated application access, no implicit trust |
| **Data** | Advanced | Encryption in transit (mTLS overlay), classification-aware policies |

Cross-cutting capability:
- **Automation & Orchestration**: Optimal — Dynamic governance loop via ServiceNow/Intune with real-time drift response

## The Trust Chain

UIAO's cryptographic trust chain:

```
GSA Federal Root CA
    │
    ├──→ UIAO Identity Certificate (Entra ID + Intune)
    │       │
    │       ├──→ Device Trust (mTLS client cert)
    │       └──→ User Trust (FIDO2 + Conditional Access)
    │
    └──→ Overlay Channel Binding (Cisco SD-WAN mTLS)
            │
            └──→ End-to-end encrypted, identity-verified tunnel
```

Every device and user must prove identity through the certificate chain before accessing any UIAO resource. There is no "trusted network" — all access is verified at every hop.

## Perimeter Collapse

UIAO's migration from TIC 2.0 to TIC 3.0 represents a deliberate **perimeter collapse**:

| TIC 2.0 (Legacy) | TIC 3.0 (UIAO) |
|------------------|-----------------|
| Centralized data center hairpin | Direct Internet Access (DIA) |
| Hardware-defined perimeter | Software-defined, identity-centric perimeter |
| VPN-based remote access | Overlay with identity-gated access |
| IP-based trust | Identity-based trust |
| Periodic compliance checks | Continuous monitoring and drift detection |

Source: `data/perimeter_collapse.yml`

## NIST SP 800-207 Alignment

| 800-207 Principle | UIAO Component |
|-------------------|----------------|
| All data sources and computing services are resources | Inventory tracked in Intune (CM-8) |
| All communication is secured regardless of location | mTLS overlay (SC-8) |
| Access is granted on a per-session basis | Conditional Access evaluates every request |
| Access is determined by dynamic policy | Risk-based, context-aware Conditional Access + Entra ID |
| Enterprise monitors all assets | Sentinel + Azure Monitor + Splunk (CA-7) |
| Authentication and authorization are dynamic and enforced before access | Entra ID + Conditional Access + PIM (IA-2) |

## Related

- [Control Planes](Control-Planes) — the six planes that implement Zero Trust
- [Compliance Mapping](Compliance-Mapping) — CISA and NIST alignment details
- [Vendor Technology Stack](Vendor-Technology-Stack) — technologies enabling Zero Trust
- [Glossary](Glossary) — Zero Trust terminology
