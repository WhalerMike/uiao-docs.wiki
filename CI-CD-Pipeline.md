# CI/CD Pipeline

The repository has **5 active workflows** and **16 disabled (deprecated) workflows**. This page describes the active workflows, the build pipeline flow, and key operational notes.

## Active Workflows

| Workflow | File | Trigger | Purpose |
|----------|------|---------|---------| 
| **Build and Deploy Documentation** | `build-docs.yml` | Push to `main` | Renders all `.qmd` → HTML via Quarto, deploys to [GitHub Pages](https://whalermike.github.io/uiao-docs/docs/index.html) |
| **PR Documentation Preview** | `pr-preview.yml` | Pull request | Renders HTML preview, uploads as artifact for review |
| **Generate Changelog** | `changelog.yml` | Push to `main` | Auto-generates changelog from commits |
| **Repository Hygiene** | `repo-hygiene.yml` | PR + push to `main` | Link validation, structure checks, general repo cleanliness |
| **Verify Commit Signatures** | `verify-signatures.yml` | PR to `main` | Ensures all commits are signed |

## Disabled Workflows

16 workflows have been disabled as part of the April 2026 cleanup. Each is set to `workflow_dispatch` only and carries a `# DEPRECATED` header. They are retained for reference but do not run automatically.

For the full cleanup history, see [Workflow Cleanup Guide](Workflow-Cleanup-Guide).

## Build Pipeline Flow

```
Push to main
    │
    ▼
build-docs.yml
    │
    ├─ Checkout repo
    ├─ Setup Quarto (quarto-dev/quarto-actions/setup@v2)
    ├─ quarto render --to html
    ├─ Upload _site/ as Pages artifact
    │
    ▼
GitHub Pages deployment
    │
    ▼
https://whalermike.github.io/uiao-docs/
```

## PR Preview Flow

```
Pull request opened or updated
    │
    ▼
pr-preview.yml
    │
    ├─ Checkout PR branch
    ├─ quarto render --to html
    ├─ Upload _site/ as workflow artifact
    │
    ▼
Download artifact from workflow run summary to review locally
```

## Operational Notes

**HTML only in CI.** The build pipeline renders HTML exclusively. DOCX, PPTX, and PDF are local-only formats — they require TinyTeX or Pandoc locally and are not built in CI. See [Rendering Locally](Rendering-Locally) for local format rendering.

**Concurrency group.** `build-docs.yml` uses a concurrency group (`pages`) to prevent overlapping deployments. If a deploy is queued when a new push lands, the queued run is cancelled and the new one starts.

**Commit signing.** `verify-signatures.yml` runs on every PR to `main`. Unsigned commits will fail the check. See [Contributing Guidelines](Contributing-Guidelines) for how to configure commit signing locally.

**Repo hygiene.** `repo-hygiene.yml` runs the `scripts/check_links.py` link validator and `scripts/validate_directory.py` structure validator. See [Governance and Drift Detection](Governance-and-Drift-Detection) for how to run these locally before pushing.

## Related

- [Workflow Cleanup Guide](Workflow-Cleanup-Guide) — cleanup history and rationale for active workflows
- [Troubleshooting](Troubleshooting) — CI/CD failure resolution
- [Rendering Locally](Rendering-Locally) — local build setup
