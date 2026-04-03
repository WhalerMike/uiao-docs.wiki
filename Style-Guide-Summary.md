# Style Guide Summary

Human-readable summary of the UIAO Style Guide (`data/style-guide.yml` v1.1). The full rendered version is at [`docs/STYLE-GUIDE.qmd`](https://whalermike.github.io/uiao-docs/docs/STYLE-GUIDE.html).

## Voice and Tone

| Attribute | Standard |
|-----------|----------|
| **Voice** | Authoritative, precise, implementation-focused |
| **Tone** | Microsoft Learn style — bold navy headings, Calibri font, clean spacing |
| **Prohibited** | Marketing language, hedging ("might," "could potentially"), vague qualifiers |

Write as if briefing a technical executive who will act on what you say.

## Core Principles

1. **Single Source of Truth** — Every fact exists in exactly one YAML file. Documents reference, never duplicate.
2. **Machine-Readable First** — YAML schemas are the authority; human-readable `.qmd` files are derived.
3. **Deterministic Output** — Same input always produces the same output. No randomness in document generation.
4. **Provenance** — Every claim traces to a source. No hallucination.

## Formatting Rules

### Headings
- `#` for document title (one per file)
- `##` for major sections
- `###` for subsections
- Never skip heading levels

### Tables
- Use standard Markdown pipe tables
- Always include a header row
- Align columns for readability in source

### Lists
- Use `-` for unordered lists (not `*`)
- Use `1.` for ordered lists
- Indent nested lists by 2 spaces

### Code and YAML
- Fence code blocks with triple backticks and language identifier
- YAML: 2-space indentation, `snake_case` keys, double-quoted strings for special characters
- Never use tabs

### Diagrams
- **PlantUML** for structured diagrams (architecture, sequence, component)
- **Gemini AI images** for high-fidelity infographics
- **Mermaid is deprecated** — do not use
- White background (`#FFFFFF`), unique IDs per image

## Canonical Definitions (Frozen)

These terms have fixed definitions that must not be altered:

### The Six Control Planes
1. **Identity** — Entra ID, ICAM, Conditional Access, PIM
2. **Addressing** — Infoblox IPAM, deterministic IP assignment
3. **Overlay** — Cisco SD-WAN, mTLS tunnels, certificate-anchored
4. **Telemetry** — Splunk, Azure Monitor, real-time observability
5. **Management** — ServiceNow, Intune, governance automation
6. **Governance** — Policy engine, drift detection, compliance loop

### The Eight Core Concepts
Conversation as Atomic Unit · Identity as Root Namespace · Deterministic Addressing · Certificate-Anchored Overlay · Telemetry as Control · Embedded Governance · Public Service First · Automation

## Compliance Language

- **FedRAMP**: Always "FedRAMP Rev 5 Moderate" (never "FedRAMP Moderate" alone)
- **NIST**: Cite as "NIST SP 800-53 Rev 5" with specific control IDs (e.g., AC-2, IA-5)
- **OSCAL**: Reference OSCAL 1.0.0 schema version

## Security and Cloud Rules

- Never expose secrets, keys, tokens, or credentials in documentation
- Cloud resources must reference approved Azure/GCC-High regions
- All architecture assumes FedRAMP High boundary unless stated otherwise

### Exceptions
Document any deviation from these rules with:
- Justification
- Approver
- Expiration date

## No-Hallucination Protocol

1. **Rules**: Every statement must be traceable to a YAML data source, an ADR, or an explicit requirement
2. **Micro-Steps**: Break complex claims into verifiable atomic assertions
3. **Validation**: Cross-reference generated content against source YAML before publishing

## Format Authority Hierarchy

Disputes resolve top-down:

1. `FORMAT-CANON.md` — ultimate format authority
2. `schemas/` — JSON Schema files for OSCAL structure
3. `AGENTS.md` — code style and file placement
4. `PROJECT-CONTEXT.md` — project context
5. Agent training — zero weight

## Related Files

| File | Role |
|------|------|
| `data/style-guide.yml` | Machine-readable source (v1.1) |
| `docs/STYLE-GUIDE.qmd` | Human-readable rendered version |
| `docs/FORMAT-CANON.qmd` | Format authority chain |
| `data/document-skeleton.yml` | Canonical document structure templates |

## Related

- [Format Decision Matrix](Format-Decision-Matrix) — when to use which style
- [Adding a New Document](Adding-a-New-Document) — applying the style guide
- [Diagram Standards](Diagram-Standards) — visual standards
