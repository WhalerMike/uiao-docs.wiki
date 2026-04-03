# Contributing Guidelines

How to contribute to the UIAO documentation repository.

## Before You Start

1. Read the [Getting Started](Getting-Started) guide to set up your environment
2. Review the [Style Guide Summary](Style-Guide-Summary) for writing standards
3. Understand the [Repository Structure](Repository-Structure) and where your contribution fits

## Contribution Workflow

### 1. Create a Branch

```bash
git checkout -b docs/your-topic-name
```

Branch naming conventions:
- `docs/` — documentation changes
- `fix/` — bug fixes (broken links, typos, YAML errors)
- `feat/` — new features (new documents, new YAML schemas)
- `chore/` — maintenance (workflow updates, config changes)

### 2. Make Your Changes

- **New documents**: See [Adding a New Document](Adding-a-New-Document)
- **YAML data changes**: Follow the YAML Canon Rules in [YAML Data Schemas](YAML-Data-Schemas)
- **Diagram changes**: Follow [Diagram Standards](Diagram-Standards) (PlantUML only, no Mermaid)
- **Workflow changes**: See [CI/CD Pipeline](CI-CD-Pipeline) for context

### 3. Test Locally

```bash
# Render your changes
quarto render docs/your-file.qmd --to html

# Or preview the full site
quarto preview
```

### 4. Commit

Write clear commit messages:

```bash
git commit -m "docs: add database adapter onboarding guide

- Created docs/adapters/database-adapter-onboarding.qmd
- Added checklist for adapter registration
- References data/vendor-stack.yml for component IDs"
```

Commit message prefixes:
- `docs:` — documentation content
- `fix:` — bug fixes
- `feat:` — new functionality
- `chore:` — maintenance, config
- `style:` — formatting, no content change

### 5. Push and Create PR

```bash
git push origin docs/your-topic-name
```

Then create a Pull Request on GitHub. The `pr-preview.yml` workflow will automatically build an HTML preview artifact.

### 6. Review Process

- PR preview artifact is available for download
- Reviewers check content accuracy, style compliance, and YAML integrity
- CI workflows validate canon schemas and link integrity

## What to Contribute

### High Value
- Fix broken cross-references (`.md` → `.qmd` links)
- Add missing YAML data entries
- Improve adapter documentation
- Add onboarding guides for new team members
- Update Phase 5 operational documents

### Style Rules to Remember

- Voice: Authoritative, precise, implementation-focused (Microsoft Learn tone)
- Diagrams: PlantUML and Gemini AI images only (Mermaid deprecated)
- YAML: 2-space indent, `snake_case` keys, block sequence style
- Links: Use relative paths with `.qmd` extension
- Format: Include `html: default` in frontmatter at minimum

## Code of Conduct

- Document what you know, not what you assume
- Follow the No-Hallucination Protocol: every claim traces to a YAML source, ADR, or requirement
- When in doubt, add a `TBD` marker rather than guessing
- Respect the Format Authority Hierarchy (FORMAT-CANON.md is supreme)

## Related

- [Getting Started](Getting-Started) — environment setup
- [Style Guide Summary](Style-Guide-Summary) — writing standards
- [Adding a New Document](Adding-a-New-Document) — `.qmd` creation
- [Troubleshooting](Troubleshooting) — common issues
