# Project Overview

Non-technical summary of the Unified Identity-Addressing-Overlay Architecture (UIAO) modernization program.

## What Is UIAO?

**UIAO** (Unified Identity-Addressing-Overlay Architecture) is a federal network modernization program that replaces legacy infrastructure silos with a unified, identity-driven, cloud-optimized architecture.

### Vision

> A fully modernized, identity-driven, cloud-optimized, telemetry-rich federal network.

### Strategic Goal

Transform the agency into a **cloud-optimized, identity-driven, telemetry-informed, Zero Trust-aligned, TIC 3.0-compliant** federal enterprise.

### Design Principle

> If it degrades the citizen interaction, it does not ship.

## The Four Pillars

UIAO is built on four core pillars, each mapped to a control plane:

| Pillar | Control Plane | Technology | What It Does |
|--------|--------------|------------|-------------|
| **U** — Identity | Identity Control Plane | Microsoft Entra ID, ICAM | Who you are — authentication, authorization, lifecycle |
| **I** — Addressing | Addressing Control Plane | Infoblox IPAM | Where you are — deterministic IP assignment, location awareness |
| **A** — Overlay | Overlay Control Plane | Cisco Catalyst SD-WAN | How you connect — encrypted, identity-gated network fabric |
| **O** — Telemetry | Telemetry Control Plane | Splunk, Azure Monitor | What's happening — real-time observability and drift detection |

Plus two supporting planes:
- **Management Plane** — ServiceNow + Intune for governance automation
- **Governance Plane** — Policy engine, compliance loop, drift response

## Compliance Alignment

| Framework | Status |
|-----------|--------|
| **FedRAMP Rev 5 Moderate** | Active alignment — OSCAL SSP/POA&M generation |
| **NIST SP 800-53 Rev 5** | Full control crosswalk |
| **CISA Zero Trust Maturity** | Advanced to Optimal across pillars |
| **TIC 3.0** | Cloud + Branch use cases |
| **OSCAL 1.0.0** | Machine-readable compliance artifacts |

## Technology Stack

| Vendor | Product | Role |
|--------|---------|------|
| Microsoft | Entra ID | Identity control plane |
| Microsoft | Intune | Device management, compliance enforcement |
| Microsoft | Sentinel | SIEM, continuous monitoring |
| Cisco | Catalyst SD-WAN | Routing control plane, overlay fabric |
| Cisco | ISE | Network access control |
| Infoblox | IPAM/DDI | Authoritative IP address management |
| ServiceNow | ITSM | Governance hub, drift alerts, incident handling |

## Repository Structure

- **[uiao-docs](https://github.com/WhalerMike/uiao-docs)** — This repository. Documentation source (Quarto `.qmd` files, YAML data schemas, CI/CD).
- **[uiao-core](https://github.com/WhalerMike/uiao-core)** — Core codebase. YAML canon → OSCAL JSON, Markdown, DOCX, PPTX, CycloneDX SBOM.

## Live Site

The rendered documentation is auto-deployed to GitHub Pages:
**[whalermike.github.io/uiao-docs](https://whalermike.github.io/uiao-docs/docs/index.html)**

## Related

- [Glossary](Glossary) — UIAO-specific terminology
- [Compliance Mapping](Compliance-Mapping) — detailed compliance crosswalks
- [Architecture Decision Records](Architecture-Decision-Records) — key decisions
