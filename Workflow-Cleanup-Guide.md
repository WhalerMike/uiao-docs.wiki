# Workflow Cleanup Guide

This page records the workflow cleanup that has been completed and documents the current active state of `.github/workflows/`. It is a historical record, not a to-do list.

## Current State (as of April 2026)

| Status | Count |
|--------|-------|
| Active | 5 |
| Disabled (deprecated) | 16 |
| **Total** | **21** |

## Active Workflows and Why

Each active workflow has a specific, non-overlapping job:

| Workflow | File | Why It's Active |
|----------|------|-----------------|
| Build and Deploy Documentation | `build-docs.yml` | Primary build. Renders HTML and deploys to GitHub Pages on every push to `main`. |
| PR Documentation Preview | `pr-preview.yml` | Enables rendered preview on every PR before merge. |
| Generate Changelog | `changelog.yml` | Auto-generates `Changelog.md` from conventional commits on push to `main`. |
| Repository Hygiene | `repo-hygiene.yml` | Runs link checker and directory structure validator on PR and push. |
| Verify Commit Signatures | `verify-signatures.yml` | Enforces signed commits on all PRs to `main`. |

## Cleanup History

### April 3, 2026 — Primary Cleanup (12 workflows disabled)

The following workflows were disabled by setting their trigger to `workflow_dispatch` only and adding a `# DEPRECATED` header. All were superseded by the Quarto pipeline introduced in `build-docs.yml`.

| Workflow | File | Reason |
|----------|------|--------|
| UDC Pipeline (AI Enhanced) | `deploy.yml` | Pre-Quarto. Used Pandoc + `gh-pages` branch deploy. Conflicts with `build-docs.yml`. |
| Generate UIAO Documents | `generate-docs.yml` | Pre-Quarto document generation. Superseded by `quarto render`. |
| Generate Artifacts | `generate-artifacts.yml` | Pre-Quarto artifact compilation. |
| Generate Pitch Artifacts | `generate_artifacts.yml` | Duplicate of `generate-artifacts.yml` (hyphen vs. underscore naming). |
| Render & Insert Diagrams | `render-and-insert-diagrams.yml` | Referenced Mermaid CLI; PlantUML is now the standard. |
| Compliance Mapping | `compliance-mapping.yml` | Redundant — validation covered by `canon-validation.yml` and `repo-hygiene.yml`. |
| Crosswalk Regeneration | `crosswalk-regeneration.yml` | Pre-Quarto regeneration step. No longer applicable. |
| Drift Detection | `drift-detection.yml` | Weekly cron that ran external checks against infrastructure state. Not applicable to this repo's scope. |
| Canon Validation | `canon-validation.yml` | Merged into `repo-hygiene.yml`. |
| CI | `ci.yml` | General CI checks consolidated into specific workflows. |
| Lint | `lint.yml` | Linting consolidated into `repo-hygiene.yml`. |
| Validate Workflow Serialization | `validate-workflow-serialization.yml` | Not worth maintaining separately. |

### CI Stabilization Pass (4 additional workflows disabled)

| Workflow | File | Reason |
|----------|------|--------|
| AI Security Audit | `ai-security-audit.yml` | Experimental; produced noisy output with no actionable signal. |
| Security Scan | `security-scan.yml` | Covered by GitHub's built-in Dependabot and code scanning. |
| Create Roadmap Issues | `create-roadmap-issues.yml` | Manual utility; owner-only use case, not team-relevant. |
| Bootstrap Adapter Layer | `push-adapters-workflow.yml` | One-time scaffolding tool. Structure is already in place. |

### Previously Disabled (pre-cleanup)

Two workflows were already disabled before the April 2026 work:

| Workflow | File | Notes |
|----------|------|-------|
| Deploy Modernization Atlas | `deploy-docs.yml` | Replaced by `build-docs.yml`. |
| Build and Deploy UIAO Docs | `docs.yml` | Replaced by `build-docs.yml`. |

## Safe Disable Pattern

If you need to disable a future workflow without deleting it:

```yaml
# DEPRECATED: [reason it was disabled]
# Kept for reference only. Manual trigger only.
name: Workflow Name
on:
  workflow_dispatch:
```

Do not delete workflow files unless the history is confirmed irrelevant. Disabled files are low-noise and useful for archaeology.

## Related

- [CI/CD Pipeline](CI-CD-Pipeline) — active workflow reference
- [Changelog](Changelog) — dated record of changes
