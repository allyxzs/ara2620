# Contributing to ARA 2620 — Mountaineer · Deserts

Thanks for helping improve this local-first, trilingual (EN/PT/ES) earth & climate agent.

## Principles
- **Local-first:** `index.html` must work offline from a single file. No accounts, no tracking, no external requests, no build step.
- **Trilingual parity (i18n):** every user-facing string exists in English, Portuguese (pt-BR) and Spanish. If you add or change a string in one language, update `README.md`, `README.pt-BR.md` and `README.es.md` — and the matching sections of `docs/guide.md` — in the same change.
- **Role accuracy:** content is specific to a Mountaineer in Deserts (heat, water budgeting, wadis, dunes, rocky ranges). Generic filler is not accepted; safety advice must be conservative.
- **Accessibility:** keep semantic HTML, visible focus, sufficient contrast, and text that survives 200% zoom.

## Development
1. Clone the repository and open `index.html` in any modern browser — that is the whole setup.
2. Edit, then run the test suite before committing:

   ```bash
   node tests/run.mjs
   ```

   Node 20 is used in CI (`.github/workflows/ci.yml`); the tests check file presence, trilingual parity markers and that the page stays self-contained.
3. If a test fails, fix the cause rather than weakening the assertion, unless the assertion itself is wrong — explain that in the commit message.

## Commits and pull requests
- One logical change per commit, with a clear imperative message (e.g. `Add desert water-budget checklist`).
- Describe what changed, why, and how you verified it (`node tests/run.mjs` output, browsers checked).
- Update `CHANGELOG.md` for user-visible changes.
- Do not commit secrets, personal location tracks, or generated files listed in `.gitignore`.

## Content guidelines
- Prefer specific, field-tested detail: temperatures, water rates, turnaround discipline, flash-flood signs.
- Never present the page as a substitute for professional forecasts, medical advice or rescue services.
- Keep translations natural, not word-for-word; preserve numbers, units and warnings exactly across languages.

## Reporting issues
Include browser/version, language selected, steps to reproduce, and whether the page was opened from disk or GitHub Pages. For translation issues, quote the exact string and suggest the correction in that language.

## License
By contributing you agree your contribution is licensed under the repository `LICENSE`.
