# Weekly knowledge review: 2026-11-30

Reviewed the [official landing page](https://learn.chatgpt.com/use-cases), [complete inventory](https://learn.chatgpt.com/use-cases/all), all 121 detail pages, and 111 linked official references on 30 November 2026 (Bangkok). The deck retains 121 use cases / 125 slides, with no additions, removals, renames, or order changes.

## Official knowledge changes

- [Build a dashboard that stays up to date](https://learn.chatgpt.com/use-cases/analyze-data-export): updated both languages for the Data plugin, product-adoption starter prompt, source/date/filter checks, scheduled refresh, and review before Sites sharing. Viewer permissions govern live connections; they do not hide data copied into the Site.
- [Analyze datasets and ship reports](https://learn.chatgpt.com/use-cases/datasets-and-reports): updated both languages for the Data plugin, weekly-active-user starter prompt, business comparisons, evidence and caveats, and sharing a Page in Space with access to linked source files.
- [Investigate an incident and test a fix](https://learn.chatgpt.com/use-cases/incident-to-tested-fix): retained new language examples and setup/fixture guidance in the source snapshot; code blocks increase from 7 to 14.
- [Turn an issue into a tested pull request](https://learn.chatgpt.com/use-cases/issue-to-tested-pr): retained new language examples, launch commands, and expected synthetic-test/evidence behavior; code blocks increase from 13 to 33. All earlier code blocks and both developer starter prompts remain unchanged. Their existing language-neutral slide workflows remain accurate. This review does not execute or certify the sample programs.

The two Data cases were checked against six new supporting references, including [Data setup](https://learn.chatgpt.com/training/data-agent/connect-your-data), [Data plugin help](https://help.openai.com/en/articles/20001518-using-the-data-plugin-in-chatgpt-work-and-codex), [Sites data connections](https://learn.chatgpt.com/docs/sites/data-and-connections), and [Sites publishing and sharing](https://learn.chatgpt.com/docs/sites/publishing-and-sharing). Thirteen changed existing-reference URLs were also reviewed; their changes do not require additional deck edits.

Of 111 supporting references, 106 supplied public content (the computer/browser training page was recovered through web extraction). Five existing limits remain: two optional 404 pages, two redirects to external event/intake pages, and one private Platform settings page deliberately skipped. None is needed to establish the four source changes. No video-viewing claim is made.

## Thai editorial review

Reviewed all 121 Thai records, paired English content, fixed slides, UI labels, and accessibility text. No separate Thai-only correction was needed. Two Thai records changed to reflect verified official knowledge; their shorter prompts are full translations of the new official prompts, not editorial summaries.

All 112 official starter prompts and nine reviewed fallbacks were checked against Thai translations. Preserved 370 core literal occurrences, 39 additional filename/flag/environment occurrences, 311 paragraph separators (432 paragraphs), and 571 list entries in each language. Every case retains four practical workflow steps and separate Human checkpoints. A second reviewer checked both changed prompt translations and sharing guidance independently.

Inventory SHA-256 (sorted keys, compact UTF-8 useCases): `2ec87f3e0e1f106ab11fc6d6874fe025c3ccb7b9fca46907224439bcc900888b`.

## Validation

- `npm run data:build`: 121 cases; source, TH/EN, generated data, indices, canonical URLs, and all 121 illustrations align.
- `npm test`: production build and 3/3 Node tests passed.
- `npx --no-install tsc --noEmit`, `node --check script.js`, and `git diff --check`: passed.
- `PYTHONDONTWRITEBYTECODE=1 python3 -m unittest discover -s tests -p 'test_*.py'`: 7/7 passed.
- Independent offline reparse of the landing, inventory, and all 121 cached detail pages exactly reproduces the live snapshot. All 14 incident and 33 issue code blocks match the official HTML after hidden line-number removal.
- Existing Playwright and Chrome passed 20 TH/EN slide/viewport states at 1440x900 and 390x844: cover and all four source-updated cases. All 16 rendered prompts matched exactly; all eight mobile slide ends and all prompt-drawer ends were reachable. Direct hashes, language toggle, keyboard navigation, contents search, images, and console checks passed, with no clipping, overlap, or horizontal overflow. Representative screenshots were visually inspected. No packages installed or CSS changes needed.

| Evidence | Thai | English |
| --- | --- | --- |
| Dashboard desktop | [TH](th-desktop-analyze-data-export.png) | [EN](en-desktop-analyze-data-export.png) |
| Report desktop | [TH](th-desktop-datasets-and-reports.png) | [EN](en-desktop-datasets-and-reports.png) |
| Dashboard mobile checkpoint | [TH](th-mobile-analyze-data-export-end.png) | [EN](en-mobile-analyze-data-export-end.png) |
| Report mobile checkpoint | [TH](th-mobile-datasets-and-reports-end.png) | [EN](en-mobile-datasets-and-reports-end.png) |
| Dashboard full prompt | [TH](th-mobile-analyze-data-export-prompt.png) | [EN](en-mobile-analyze-data-export-prompt.png) |
| Report full prompt | [TH](th-mobile-datasets-and-reports-prompt.png) | [EN](en-mobile-datasets-and-reports-prompt.png) |

The TH/EN toggle, Suphakorn P. credit, visual system, licenses, and Sites configuration are preserved. Full ignored evidence is under `output/knowledge-review/2026-11-30` and `output/playwright/2026-11-30`.
