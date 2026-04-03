# Glossary

Canonical definitions for UIAO-specific terminology. These terms are **frozen** — their definitions must not be altered without governance approval. Source: `docs/11_GlossaryAndDefinitions.qmd`.

## A

**AC-4 (Access Control)** — NIST control for information flow enforcement. In UIAO, implemented via Cisco SD-WAN overlay policies gating traffic by verified identity and deterministic IP.

**Addressing Control Plane** — The architectural layer responsible for deterministic IP assignment and location awareness. Powered by Infoblox IPAM.

**Asset Inventory (CM-8)** — NIST control for system component inventory. UIAO uses Intune for automated real-time hardware/software inventory.

## B

**Baseline Configuration (CM-2)** — The approved configuration state against which drift is detected. Stored in YAML canon schemas.

**Branch Modernization** — The initiative to replace legacy branch office infrastructure (TIC 2.2 hardware silos) with identity-centric, software-defined connectivity.

## C

**CA-7 (Continuous Monitoring)** — NIST control requiring ongoing awareness of security posture. Implemented via ServiceNow + Microsoft Sentinel.

**Certificate-Anchored Overlay** — UIAO's approach to network security: all overlay tunnels are cryptographically anchored to the GSA Federal Root CA via mTLS.

**CMDB (Configuration Management Database)** — ServiceNow's authoritative record of all IT assets and their relationships.

**Conditional Access** — Entra ID feature that enforces access policies based on user, device, location, and risk signals.

**Conversation** — The atomic unit of interaction in UIAO. Every system action traces to a conversation between an identity, an address, and a service.

**Crosswalk** — A mapping between two compliance frameworks (e.g., NIST 800-53 → FedRAMP → CISA Zero Trust).

## D

**Deterministic Addressing** — Every device and service receives a predictable, identity-bound IP address from Infoblox IPAM. No DHCP randomness.

**DIA (Direct Internet Access)** — A TIC 3.0 use case allowing branch offices to access cloud services without backhauling through a central data center.

## E

**E911** — Enhanced 911 service. Location inference must support emergency calling compliance.

**Entra ID** — Microsoft's identity and access management platform (formerly Azure AD). The UIAO identity control plane.

## F

**FedRAMP 20x** — The next generation of the Federal Risk and Authorization Management Program, emphasizing automation and continuous monitoring.

**Frozen State** — A version-locked configuration or definition that cannot be modified without formal governance approval.

## G

**Governance** — The policy enforcement and compliance verification layer. Encompasses drift detection, automated remediation, and audit trail generation.

## H

**HLD (High-Level Design)** — Architecture-level design document showing major components and their relationships.

## I

**Identity Assurance** — The level of confidence that a claimed identity is genuine. Mapped to NIST SP 800-63 assurance levels.

**Identity Control Plane** — The foundational UIAO layer. All access decisions start with verified identity. Components: Entra ID, ICAM, Conditional Access, PIM, Lifecycle Automation.

**INR (Intelligent Network Routing)** — Microsoft's network routing service providing real-time telemetry-driven path selection.

**IPAM (IP Address Management)** — Centralized management of IP address allocation. Infoblox is the UIAO authoritative IPAM.

## K

**KSI (Key Security Indicator)** — Measurable security metrics that feed into the continuous monitoring and compliance verification pipeline.

## L

**LLD (Low-Level Design)** — Detailed technical design specifying exact configurations, interfaces, and parameters.

**Location Inference** — The ability to determine a device's physical location from its network identity and addressing data.

## M

**Management Plane** — The operational control layer. ServiceNow (governance hub) + Intune (device management). Handles drift alerts, incident response, and policy enforcement.

**mTLS (Mutual TLS)** — Both client and server authenticate each other using certificates. UIAO's overlay fabric uses mTLS anchored to the GSA Federal Root CA.

## N

**NIST SP 800-53 Rev 5** — The primary federal security and privacy control catalog. UIAO maps all architecture decisions to specific 800-53 controls.

**NIST SP 800-63** — Digital identity guidelines defining authentication and identity proofing assurance levels.

## O

**Overlay** — The encrypted network fabric (Cisco SD-WAN) that connects UIAO endpoints. All traffic traverses the overlay, never the underlay directly.

## P

**PIM (Privileged Identity Management)** — Entra ID feature for just-in-time, time-bound administrative access.

**Public Service First** — UIAO design principle: if a change degrades the citizen interaction, it does not ship.

## R

**Runtime Model** — The operational state of the UIAO system at any given moment, including active identities, addresses, overlays, and telemetry streams.

## S

**SCuBA** — Secure Cloud Business Applications. CISA's framework for securing cloud services, integrated into UIAO's continuous monitoring via GitHub Actions.

**SD-WAN** — Software-Defined Wide Area Network. Cisco Catalyst SD-WAN provides the UIAO overlay routing control plane.

**Segmentation** — Network segmentation enforced through identity-gated overlay policies rather than traditional VLAN/firewall rules.

**ServiceNow** — ITSM platform serving as the UIAO governance hub. Centralizes drift alerts, incident handling, change management, and compliance evidence.

## T

**Telemetry** — Real-time observability data (logs, metrics, traces) from all control planes. Feeds continuous monitoring, drift detection, and compliance verification.

**TIC 3.0** — Trusted Internet Connections 3.0. CISA's modernized framework for securing federal network connections, including cloud and branch use cases.

## Related

- [Project Overview](Project-Overview) — what UIAO is
- [Compliance Mapping](Compliance-Mapping) — how terms map to frameworks
- [Style Guide Summary](Style-Guide-Summary) — frozen definitions policy
