# CI/CD Pipeline

The repository has 25 GitHub Actions workflows. This page catalogs each one, its trigger, and its current status.

## Primary Workflows (Active)

These are the workflows that run regularly and are essential to the documentation pipeline.

### Build and Deploy

| Workflow | File | Trigger | Purpose |
|----------|------|---------|---------|
| **Build and Deploy Documentation** | `build-docs.yml` | Push to `main` | Renders all `.qmd` → HTML via Quarto, deploys to [GitHub Pages](https://whalermike.github.io/uiao-docs/docs/index.html) |
| **PR Documentation Preview** | `pr-preview.yml` | Pull request | Renders HTML preview, uploads as artifact for review |

### Validation and Quality

| Workflow | File | Trigger | Purpose |
|----------|------|---------|---------|
| **CI** | `ci.yml` | Push to `main` | General continuous integration checks |
| **Canon Validation** | `canon-validation.yml` | PR (paths: data/) | Validates YAML canon schemas against expected structure |
| **Lint** | `lint.yml` | Push to `main` | Linting checks on source files |
| **Repository Hygiene** | `repo-hygiene.yml` | PR + Push | General repo cleanliness checks |
| **Validate Workflow Serialization** | `validate-workflow-serialization.yml` | Push to `main` | Ensures workflow files are well-formed |

### Security

| Workflow | File | Trigger | Purpose |
|----------|------|---------|---------|
| **AI Security Audit** | `ai-security-audit.yml` | Push to `main` | AI-driven security review of changes |
| **Security Scan** | `security-scan.yml` | Push to `main` | Automated security scanning |
| **Verify Commit Signatures** | `verify-signatures.yml` | PR to `main` | Ensures commits are signed |

### Documentation Generation

| Workflow | File | Trigger | Purpose |
|----------|------|---------|---------|
| **Generate UIAO Documents** | `generate-docs.yml` | Push to `main` | Generates documents from YAML data schemas |
| **Generate Artifacts** | `generate-artifacts.yml` | Push + manual | Produces compiled documentation artifacts |
| **Generate Pitch Artifacts** | `generate_artifacts.yml` | Push to `main` | Generates pitch/presentation artifacts |
| **Render & Insert Diagrams** | `render-and-insert-diagrams.yml` | Push + manual | Renders diagrams and inserts them into documents |

### Compliance and Governance

| Workflow | File | Trigger | Purpose |
|----------|------|---------|---------|
| **Compliance Mapping** | `compliance-mapping.yml` | PR (paths: data/) | Validates compliance crosswalk data |
| **Crosswalk Regeneration** | `crosswalk-regeneration.yml` | Push to `main` | Regenerates compliance crosswalk documents |
| **Drift Detection** | `drift-detection.yml` | Weekly (Mon 06:00 UTC) | Detects configuration drift from baseline |

### Automation

| Workflow | File | Trigger | Purpose |
|----------|------|---------|---------|
| **Generate Changelog** | `changelog.yml` | Push to `main` | Auto-generates changelog from commits |
| **Create Roadmap Issues** | `create-roadmap-issues.yml` | Manual | Creates GitHub Issues from roadmap YAML data |
| **Bootstrap Adapter Layer** | `push-adapters-workflow.yml` | Manual | Scaffolds adapter documentation structure |
| **Rename Visual Assets** | `rename-visuals.yml` | Manual | Batch-renames visual assets to canonical names |

## Legacy / Disabled Workflows

| Workflow | File | Status | Notes |
|----------|------|--------|-------|
| **Deploy Modernization Atlas** | `deploy-docs.yml` | DISABLED | Replaced by `build-docs.yml` (Quarto pipeline) |
| **Build and Deploy UIAO Docs** | `docs.yml` | DISABLED | Replaced by `build-docs.yml` (Quarto pipeline) |
| **UDC Pipeline (AI Enhanced)** | `deploy.yml` | Active but separate | Gemini Imagen diagram generation + Pandoc compilation (pre-Quarto pipeline) |
| **Publish to PyPI** | `publish.yml` | Active | Triggers on GitHub Release (for uiao-core package) |

## How the Build Pipeline Works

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
deploy (GitHub Pages)
    │
    ▼
https://whalermike.github.io/uiao-docs/
```

## Workflow Notes

- **No TinyTeX in CI**: The build pipeline only renders HTML. DOCX/PPTX/PDF are local-only formats.
- **Concurrency**: The `build-docs.yml` workflow uses a concurrency group (`pages`) to prevent overlapping deployments.
- **Copilot activity**: GitHub Copilot has pushed commits affecting several workflows. Legacy workflows may need cleanup.

## Related

- [Troubleshooting](Troubleshooting) — CI/CD failure resolution
- [Getting Started](Getting-Started) — local setup
