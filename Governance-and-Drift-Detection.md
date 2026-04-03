# Governance and Drift Detection

This page covers the operational mechanics of drift checking in this repository: how to run checks locally, what the `repo-hygiene.yml` workflow validates, and how to use the link checker script. 

Drift concepts, the governance loop, KSI definitions, and the Phase 5 runtime model are documented in the rendered site. See [`16_DriftDetectionStandard.qmd`](https://whalermike.github.io/uiao-docs/docs/index.html) for the authoritative reference.

## What "Drift" Means Here

In this repository context, drift means:

- **Broken internal links** — a `.qmd` file references another document or image that has moved or been deleted
- **Directory structure violations** — expected directories or files are missing
- **Unsigned commits** — commits reaching `main` without a valid GPG or SSH signature
- **Stale workflow files** — workflow files with active triggers that are no longer intentional

## Running Checks Locally

Run these before pushing to catch issues that `repo-hygiene.yml` would flag in CI.

### Link Checker

```bash
python scripts/check_links.py
```

Validates internal cross-references in `.qmd` files. Reports broken links with file name and line number. Fix all reported issues before opening a PR.

### Directory Structure Validator

```bash
python scripts/validate_directory.py
```

Checks that expected directories (`docs/`, `data/`, `.github/workflows/`, `scripts/`) are present and that required files exist. Fails with a list of missing items.

### Full Local Check (both scripts)

```bash
python scripts/check_links.py && python scripts/validate_directory.py
```

Both scripts exit with a non-zero code on failure, so this chain stops at the first error.

## What `repo-hygiene.yml` Checks

The `repo-hygiene.yml` workflow runs on every PR and push to `main`. It executes the same two scripts above in CI:

1. `python scripts/check_links.py` — fails the workflow if any broken internal links are found
2. `python scripts/validate_directory.py` — fails the workflow if required structure is missing

If the workflow fails, the PR cannot be merged until the issues are resolved. Check the workflow run logs for the specific file and line number.

## Commit Signature Verification

`verify-signatures.yml` runs on every PR to `main`. It checks that all commits in the PR branch are signed.

To configure commit signing locally:

```bash
# List available GPG keys
gpg --list-secret-keys --keyid-format=long

# Configure Git to use your key
git config --global user.signingkey <KEY_ID>
git config --global commit.gpgsign true
```

For SSH signing (GitHub's preferred method), see the [GitHub documentation on commit signing](https://docs.github.com/en/authentication/managing-commit-signature-verification/signing-commits).

## Interpreting Workflow Failures

| Failure | Likely Cause | Fix |
|---------|-------------|-----|
| `check_links.py` fails | A `.qmd` file references a moved or deleted file | Update the reference or restore the file |
| `validate_directory.py` fails | A required directory or file is missing | Restore the missing item or update the validator if the structure changed intentionally |
| `verify-signatures.yml` fails | One or more commits in the PR are unsigned | Amend and re-sign, or rebase with signing enabled |

## Related

- [CI/CD Pipeline](CI-CD-Pipeline) — workflow reference
- [Troubleshooting](Troubleshooting) — general build and CI failure fixes
- [Contributing Guidelines](Contributing-Guidelines) — branch and commit conventions
