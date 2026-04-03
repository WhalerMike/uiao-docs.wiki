# Working with Adapters

Adapters are the integration layer of the UIAO architecture — they connect external systems (databases, identity providers, network controllers) to the canonical UIAO framework.

## What Is an Adapter?

An adapter is a standardized interface that:
- Maps vendor-specific data to UIAO's canonical schema
- Provides drift detection against the expected baseline
- Follows a defined onboarding lifecycle
- Produces telemetry for the continuous monitoring pipeline

## Adapter Documentation

All adapter documentation lives in `docs/adapters/`:

| Document | Purpose |
|----------|---------|
| [`adapter-contract.qmd`](https://whalermike.github.io/uiao-docs/docs/adapters/adapter-contract.html) | The binding contract all adapters must fulfill |
| [`canonical-definition-of-a-uiao-adapter.qmd`](https://whalermike.github.io/uiao-docs/docs/adapters/canonical-definition-of-a-uiao-adapter.html) | Full canonical definition — structure, lifecycle, responsibilities |
| [`adapter-responsibilities-diagram-set.qmd`](https://whalermike.github.io/uiao-docs/docs/adapters/adapter-responsibilities-diagram-set.html) | Visual diagrams of adapter responsibilities |
| [`database-adapters.qmd`](https://whalermike.github.io/uiao-docs/docs/adapters/database-adapters.html) | Database-specific adapter specifications |
| [`database-adapter-onboarding-checklist.qmd`](https://whalermike.github.io/uiao-docs/docs/adapters/database-adapter-onboarding-checklist.html) | Step-by-step checklist for onboarding a database adapter |
| [`database-adapter-drift-detection.qmd`](https://whalermike.github.io/uiao-docs/docs/adapters/database-adapter-drift-detection.html) | How drift detection works for database adapters |

## Adapter Lifecycle

1. **Define** — Create the adapter contract (inputs, outputs, control mappings)
2. **Onboard** — Follow the onboarding checklist; register in the adapter registry (`data/` YAML)
3. **Validate** — Run drift detection to verify baseline compliance
4. **Monitor** — Continuous telemetry feeds into the governance loop

## Related YAML Data

| File | Content |
|------|---------|
| `data/vendor-stack.yml` | Core technology partners and their adapter roles |
| `data/inventory-items.yml` | System inventory items derived from core stack components |
| `data/monitoring-sources.yml` | Telemetry sources that feed continuous monitoring |

## Adding a New Adapter

1. Create a new `.qmd` file in `docs/adapters/` (e.g., `docs/adapters/my-new-adapter.qmd`)
2. Follow the structure in `adapter-contract.qmd` for required sections
3. Register the adapter in the appropriate `data/*.yml` schema
4. Add drift detection rules
5. Document the onboarding checklist

See [Adding a New Document](Adding-a-New-Document) for general `.qmd` creation guidance.

## Related

- [YAML Data Schemas](YAML-Data-Schemas) — all data files
- [Compliance Mapping](Compliance-Mapping) — how adapters map to NIST controls
- [Diagram Standards](Diagram-Standards) — adapter diagrams
