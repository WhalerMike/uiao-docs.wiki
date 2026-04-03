# Meeting Notes

Running log of working-group decisions and meeting outcomes.

---

## Template

Use this template for new meeting entries. Add newest entries at the top.

```markdown
## YYYY-MM-DD — Meeting Title

**Attendees**: Name, Name, Name
**Duration**: X minutes

### Agenda
1. Topic 1
2. Topic 2

### Decisions
- [ ] Decision made

### Action Items
- [ ] @person — Action item (due: YYYY-MM-DD)

### Notes
Free-form notes.

---
```

## 2026-04-03 — Documentation Pipeline Standup

**Attendees**: Michael Stratton
**Duration**: Ongoing (async)

### Decisions
- Quarto adopted as the documentation rendering engine (replaces raw Pandoc)
- PlantUML + Gemini AI images are the diagram standard (Mermaid deprecated)
- GitHub Pages enabled for auto-deployment from `main`
- Microsoft Learn tone and visual style adopted for all documentation
- Format authority hierarchy established: FORMAT-CANON.md > schemas/ > AGENTS.md

### Action Items
- [x] Implement Quarto pipeline (`_quarto.yml`, workflows, `.md` → `.qmd` migration)
- [x] Fix CI/CD workflows (TinyTeX, input-dir, PDF rendering)
- [x] Enable GitHub Pages and verify deployment
- [x] Create wiki with operational guides
- [ ] Replace placeholder `data/docx-reference.docx` with styled template
- [ ] Replace placeholder `data/pptx-reference.pptx` with styled template
- [ ] Install Quarto locally and run first test renders
- [ ] Clean up legacy/disabled workflows

---

_Add new meeting entries above this line._
