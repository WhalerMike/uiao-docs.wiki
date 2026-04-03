# Troubleshooting

Common issues and their solutions when working with the UIAO documentation system.

## Quarto Installation and Setup

### `quarto: command not found`

**Cause**: Quarto is not installed or not in your PATH.

**Fix**:
1. Download from [quarto.org/docs/get-started](https://quarto.org/docs/get-started/)
2. Windows: Run the `.msi` installer, then restart your terminal
3. macOS: `brew install quarto`
4. Verify: `quarto --version`

### `No TeX installation was detected`

**Cause**: Rendering to PDF format without TinyTeX installed.

**Fix**:
- Install TinyTeX: `quarto install tinytex`
- Or avoid PDF: `quarto render --to html` (recommended for most use cases)

> **Note**: The CI pipeline only renders HTML. PDF is a local-only format.

## Rendering Errors

### `Error parsing YAML metadata at (line X, column Y)`

**Cause**: Malformed YAML frontmatter in a `.qmd` file. Common culprits:
- Trailing `---` at the end of a file (Quarto interprets it as a second YAML block)
- Indentation errors in frontmatter
- Special characters in unquoted strings

**Fix**:
1. Open the file referenced in the error
2. Check the YAML frontmatter between the `---` delimiters
3. Remove any trailing `---` at the end of the file
4. Validate YAML indentation (2 spaces, no tabs)

### `Unable to resolve link target: docs/some-file.md`

**Cause**: Cross-references still point to `.md` files after the `.md → .qmd` migration.

**Fix**: Update the link to use `.qmd` extension:
```markdown
<!-- Wrong -->
[Link text](docs/00_CorePrinciples.md)

<!-- Right -->
[Link text](docs/00_CorePrinciples.qmd)
```

### `property name input-dir is invalid`

**Cause**: `_quarto.yml` uses a non-existent Quarto property.

**Fix**: The `input-dir` property doesn't exist. Use `render:` instead:
```yaml
project:
  render:
    - docs/**/*.qmd
```

### Render hangs or is very slow

**Cause**: Rendering all 132+ files takes time, especially for non-HTML formats.

**Fix**: Render single files during development:
```bash
quarto render docs/my-file.qmd --to html
```

## CI/CD Issues

### Build workflow fails with `setup-tinytex@v2` error

**Cause**: The `quarto-dev/quarto-actions/setup-tinytex@v2` action does not exist as a standalone sub-action.

**Fix**: Remove the TinyTeX step from the workflow. TinyTeX is only needed for PDF output, and CI only builds HTML. This has been fixed in the current `build-docs.yml`.

### Deploy fails with `Failed to create deployment (status: 404)`

**Cause**: GitHub Pages is not enabled for the repository.

**Fix**:
1. Go to **Settings → Pages** in the repository
2. Set Source to **GitHub Actions**
3. Re-run the failed workflow

### Workflow fails due to `upload-artifact@v7`

**Cause**: `actions/upload-artifact@v7` may not exist yet.

**Fix**: Use `actions/upload-artifact@v4` (current stable version).

## Git Issues

### `.qmd` files not showing up in commits

**Cause**: The `.gitignore` may have a `*.qmd` rule (this was present and has been fixed).

**Fix**: Check `.gitignore` for overly broad patterns. The current `.gitignore` correctly excludes only `_site/` and `exports/` output directories.

### Push rejected — remote contains work you don't have

**Cause**: Another contributor (or GitHub Copilot) pushed changes since your last pull.

**Fix**:
```bash
git pull --rebase origin main
git push origin main
```

## Reference Template Issues

### DOCX output doesn't have expected styling

**Cause**: The `data/docx-reference.docx` may still be the placeholder file.

**Fix**: Replace it with your styled reference template that contains the Word styles Quarto maps to (Heading 1–6, Body Text, Table Grid, etc.).

### PPTX output looks generic

**Cause**: Same issue — `data/pptx-reference.pptx` may be the placeholder.

**Fix**: Replace with your branded PowerPoint template.

## Still Stuck?

1. Check the [Quarto documentation](https://quarto.org/docs/guide/)
2. Review the [CI/CD Pipeline](CI-CD-Pipeline) wiki page for workflow details
3. Open a GitHub Issue in [uiao-docs](https://github.com/WhalerMike/uiao-docs/issues)

## Related

- [Getting Started](Getting-Started) — initial setup
- [Rendering Locally](Rendering-Locally) — render commands
- [CI/CD Pipeline](CI-CD-Pipeline) — workflow details
