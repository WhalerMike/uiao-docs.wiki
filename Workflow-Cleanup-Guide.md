# Workflow Cleanup Guide

The repository has 25 GitHub Actions workflows, several of which are legacy, disabled, or redundant. This guide identifies cleanup opportunities.

## Current State

| Status | Count | Details |
|--------|-------|---------|
| Active and essential | 12 | Core build, validation, security, compliance |
| Active but legacy | 5 | Pre-Quarto pipelines, may conflict |
| Disabled | 2 | Already marked manual-trigger-only |
| Redundant | 3 | Overlapping functionality |
| Utility | 3 | Manual-trigger tools |

## Recommended Actions

### Remove or Disable (Legacy Pre-Quarto)

These workflows were created before the Quarto pipeline and are now superseded:

| Workflow | File | Reason | Action |
|----------|------|--------|--------|
| UDC Pipeline (AI Enhanced) | `deploy.yml` | Uses Pandoc, deploys to `gh-pages` branch — conflicts with Quarto `build-docs.yml` which deploys via Pages artifact | Disable or remove |
| Generate UIAO Documents | `generate-docs.yml` | Pre-Quarto document generation pipeline | Disable |
| Generate Pitch Artifacts | `generate_artifacts.yml` | Overlaps with `generate-artifacts.yml` (note underscore vs hyphen) | Merge or remove one |

### Review for Relevance

| Workflow | File | Question |
|----------|------|----------|
| Render & Insert Diagrams | `render-and-insert-diagrams.yml` | Still references Mermaid CLI — needs update for PlantUML pipeline |
| Publish to PyPI | `publish.yml` | Belongs to `uiao-core`, not `uiao-docs` — should it be here? |
| Bootstrap Adapter Layer | `push-adapters-workflow.yml` | Manual scaffolding tool — still needed? |

### Already Disabled (No Action Needed)

| Workflow | File |
|----------|------|
| Deploy Modernization Atlas | `deploy-docs.yml` |
| Build and Deploy UIAO Docs | `docs.yml` |

## Duplicate Detection

### `generate-artifacts.yml` vs `generate_artifacts.yml`

Two files with nearly identical names (hyphen vs underscore):
- `generate-artifacts.yml` — "Generate Artifacts" (push + manual)
- `generate_artifacts.yml` — "Generate Pitch Artifacts" (push to main)

**Recommendation**: Merge into a single workflow or clearly differentiate their purposes.

## Cleanup Steps

1. **Audit each workflow** — run each one to verify it still works
2. **Disable legacy workflows** — add `workflow_dispatch` only trigger and comment explaining deprecation
3. **Remove dead code** — delete workflows that are fully replaced by the Quarto pipeline
4. **Update Mermaid references** — `render-and-insert-diagrams.yml` should reference PlantUML
5. **Consolidate duplicates** — merge `generate-artifacts.yml` and `generate_artifacts.yml`

## Safe Disable Pattern

To disable a workflow without deleting it:

```yaml
# DEPRECATED: Replaced by build-docs.yml (Quarto pipeline)
# Kept for reference only — manual trigger
name: Legacy Pipeline Name
on:
  workflow_dispatch:  # Manual trigger only
```

## Related

- [CI/CD Pipeline](CI-CD-Pipeline) — full workflow inventory
- [Changelog](Changelog) — track cleanup as it happens
