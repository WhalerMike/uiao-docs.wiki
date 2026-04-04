# Diagram Standards

UIAO uses two diagram pipelines. Mermaid is deprecated for this repository.

## Diagram Pipelines

| Pipeline | Use Case | Output | Rendering |
|----------|----------|--------|-----------|
| **PlantUML** | Structured diagrams (architecture, sequence, component, state) | PNG | Server-rendered via `plantuml.com/plantuml/png/` |
| **Gemini AI Images** | High-fidelity infographics, conceptual visuals | PNG | Generated via Gemini Imagen 4.0 API |

> **Mermaid is deprecated** in `uiao-docs`. Do not add Mermaid diagrams. All new diagrams must use PlantUML or Gemini AI images.

## PlantUML Conventions

### Embedding in `.qmd` Files

PlantUML diagrams are rendered as server-side PNGs using the PlantUML web service:

```markdown
![Diagram Title](https://www.plantuml.com/plantuml/png/ENCODED_STRING)
```

To generate the encoded string:
1. Write your PlantUML source
2. Use [plantuml.com](https://www.plantuml.com/plantuml/uml/) to encode it
3. Embed the PNG URL in your `.qmd` file

### Pre-rendered PNGs

For complex diagrams, pre-render the PNG and store it in `docs/images/`:

```markdown
![Documentation Landscape](images/documentation-landscape-comparison.png)
```

### Style Rules

- **Background**: White (`#FFFFFF`) — no transparent backgrounds
- **IDs**: Every diagram must have a unique identifier
- **Colors**: Use UIAO brand colors where applicable
- **Font**: Default PlantUML font (no custom fonts)
- **Size**: Render at sufficient resolution for both web and print (300+ DPI for pre-rendered)

### Example PlantUML Source

```plantuml
@startuml
skinparam backgroundColor #FFFFFF
skinparam shadowing false

package "Identity Plane" {
  [Entra ID] --> [Conditional Access]
  [Conditional Access] --> [PIM]
}

package "Overlay Plane" {
  [Cisco SD-WAN] --> [mTLS Tunnels]
}

[Entra ID] --> [Cisco SD-WAN] : Identity-gated access
@enduml
```

## Gemini AI Images

Used for high-fidelity conceptual visuals that PlantUML cannot produce:

- Architecture overview infographics
- Conceptual diagrams with custom styling
- Marketing/executive-facing visuals

### Gemini Pipeline

The `deploy.yml` workflow handles Gemini image generation:
1. Triggered by changes to `src/templates/` or `scripts/generate_diagrams.py`
2. Uses the Gemini Imagen 4.0 API (`GEMINI_API_KEY` secret)
3. Outputs to `assets/generated_diagrams/`

### Routing Rules

- Files tagged `diagram-owner: gemini` → Gemini pipeline
- All other diagrams → PlantUML
- No file is processed by both pipelines

## Current State

As of April 2026, 44 PlantUML server-rendered diagrams are embedded across 23 `.qmd` files. 8 Gemini AI image placeholders remain in `leadership_briefing_v1.0.qmd` pending generation.

## YAML Diagram Registry

The `generation-inputs/diagrams.yaml` file in `uiao-core` catalogs diagram definitions with their metadata and pipeline assignment. In `uiao-docs`, the `data/diagrams.yml` file provides the documentation-side registry.

## Related

- [Style Guide Summary](Style-Guide-Summary) — formatting rules including diagram standards
- [Adding a New Document](Adding-a-New-Document) — embedding diagrams in docs
- [CI/CD Pipeline](CI-CD-Pipeline) — how diagram rendering workflows run
