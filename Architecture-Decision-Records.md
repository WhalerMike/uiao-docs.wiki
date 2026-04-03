# Architecture Decision Records

ADRs document significant architectural decisions, their context, and their consequences. UIAO ADRs live in two locations: `docs/adr/` and `docs/` (root-level numbered files).

## ADR Index

### Core ADRs

| ADR | Title | Status |
|-----|-------|--------|
| [0001](https://whalermike.github.io/uiao-docs/docs/0001-package-restructure.html) | Restructure uiao-core as a Python Package with Type Safety and CLI | Accepted (2026-03-23) |
| [0002](https://whalermike.github.io/uiao-docs/docs/0002-testing-and-ssp-migration.html) | Testing and SSP Migration | Accepted |
| [0003](https://whalermike.github.io/uiao-docs/docs/0003-config-hardening-dependency-consolidation.html) | Config Hardening and Dependency Consolidation | Accepted |
| [0004](https://whalermike.github.io/uiao-docs/docs/0004-final-migration-lint-dry-and-pilot-packaging.html) | Final Migration, Lint, Dry Run, and Pilot Packaging | Accepted |
| [0005](https://whalermike.github.io/uiao-docs/docs/0005-dev-repo-promotion-workflow.html) | Dev Repo Promotion Workflow | Accepted |

### Weekly Critiques

| Document | Title |
|----------|-------|
| [Week 1 Critique](https://whalermike.github.io/uiao-docs/docs/0001-week1-critique.html) | Week 1 implementation review |
| [Week 2 Critique](https://whalermike.github.io/uiao-docs/docs/0002-week2-critique.html) | Week 2 implementation review |
| [Week 3 Critique](https://whalermike.github.io/uiao-docs/docs/0003-week3-critique.html) | Week 3 implementation review |
| [Week 4 Critique](https://whalermike.github.io/uiao-docs/docs/0004-week4-critique.html) | Week 4 implementation review |

## ADR Structure

Every ADR follows this format (per the UIAO Document Skeleton):

```markdown
# ADR-NNNN: Title

## Status
Accepted / Proposed / Deprecated / Superseded

## Context
What motivated this decision? What constraints exist?

## Decision
What was decided and why?

## Consequences
What are the positive and negative impacts?

## Compliance Notes
How does this decision affect FedRAMP / NIST / OSCAL compliance?
```

## Writing a New ADR

1. Determine the next number: check existing ADRs in `docs/adr/` and `docs/`
2. Create `docs/adr/NNNN-short-title.qmd` with standard frontmatter
3. Follow the structure above
4. Set status to `Proposed`
5. Submit a PR for review
6. After approval, update status to `Accepted`

### Naming Convention

```
docs/adr/0006-descriptive-kebab-title.qmd
```

## Related

- [Adding a New Document](Adding-a-New-Document) — general `.qmd` creation
- [Style Guide Summary](Style-Guide-Summary) — writing standards
