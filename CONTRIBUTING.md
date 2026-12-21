# Contributing to ARA 2870 — Historian · Ancient Festivals

Thank you for improving this local-first, trilingual (EN/PT/ES) history and heritage agent.

## Principles
- **Local-first:** `index.html` must work offline from the filesystem; no accounts, trackers, external fonts, or network calls for core features.
- **Evidence first:** historical claims about Ancient Festivals need a source type and an uncertainty note; never present folklore as attested fact.
- **i18n parity:** every user-facing string exists in English, Portuguese (PT-BR), and Spanish (ES) with the same meaning and terminology; update `README.md`, `README.pt-BR.md`, and `README.es.md` together.

## Before you commit
1. Open `index.html` locally and check EN/PT/ES switching, keyboard access, and small screens.
2. Run the test suite:

   ```bash
   node tests/run.mjs
   ```

3. Keep commits small and descriptive; one concern per commit.

## Content guidelines
- Prefer museum, university, and primary-source references; name the source type (inscription, calendar, literary account).
- Keep festival names consistent across languages (Saturnalia/Saturnália, Panathenaea/Panateneias).
- Accessibility: semantic headings, alt text for `docs/banner.svg` usage, sufficient contrast.
