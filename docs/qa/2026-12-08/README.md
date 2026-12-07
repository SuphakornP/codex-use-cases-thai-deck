# Bilingual deck review, 8 December 2026 (Bangkok)

The [official catalog](https://learn.chatgpt.com/use-cases/all) reviewed on 7 December contains 121 cases, with 116 in new positions. All case titles, slugs, canonical URLs and primary starter prompts match the previous review.

## Official changes

The finance slide now offers two paths. Eligible U.S. Free, Go, Plus and Pro users can review 30 days of connected accounts in Finances on the web, iOS or Android. Where the relevant email plugin is available, users can instead search 13 months of Gmail or Outlook Email for recurring bills and renewals. The slide distinguishes a receipt or renewal notice from a confirmed charge, directs readers to statements and provider billing pages, and keeps the read-only limits explicit. The original 30-day `@Finances` starter remains the one the drawer copies. [Official finance use case](https://learn.chatgpt.com/use-cases/track-bills-subscriptions-and-spending) · [Finances availability](https://help.openai.com/en/articles/20001222-finances-in-chatgpt)

Sixteen official starter sections display a model and reasoning effort. The deck shows the labels outside the copied text in both languages. Five Astra cases gained an effort label, six changed the displayed model name to GPT-6.2 Astra, and five retain existing Luna settings. The other 105 cases have no such pair. [Official slide-deck example](https://learn.chatgpt.com/use-cases/generate-slide-decks) · [Official PRD example](https://learn.chatgpt.com/use-cases/draft-prds-from-sources)

| Model | Effort | Use cases |
| --- | --- | --- |
| GPT-6.2 Astra | Low | `zoom-meeting-follow-ups` |
| GPT-6.2 Astra | Medium | `generate-slide-decks`, `cfo-board-reporting-pack`, `scenario-tradeoff-model`, `code-migrations`, `revise-lesson-package` |
| GPT-6.2 Astra | High | `discover-protein-folding-architectures`, `target-prioritization`, `scrna-seq-post-count-qc`, `synthesize-research-evidence` |
| GPT-6.2 Astra | Extra high | `draft-prds-from-sources` |
| Luna | Medium | `clean-messy-data`, `cash-flow-forecast`, `slack-action-triage` |
| Luna | Extra high | `daily-work-brief`, `kpi-root-cause-analysis` |

We reviewed the [landing page](https://learn.chatgpt.com/use-cases), inventory, all 121 details and 113 linked official reference URLs. Of the supporting URLs, 108 yielded readable public content across 90 destinations. Two optional pages returned 404. The remaining exceptions were an external event listing, an intake form without readable guidance, and private Platform settings. Of 111 previously linked URLs, 23 had textual changes. These introduced no further changes to the deck.

## Thai editorial corrections

| Case | Correction |
| --- | --- |
| `generate-slide-decks` | Check slide readability as well as layout and source support. |
| `daily-work-brief` | Include work that can wait and clarify the hourly schedule. |
| `clean-messy-data` | Distinguish monetary amounts from exchange rates and preserve empty cells. |
| `set-up-security-context` | Clarify system entry points and that the saved context applies to future scans. |
| `create-custom-review-workflows-with-github-actions` | State explicitly that the contents permission is read-only. |
| `iterate-on-difficult-problems` | Identify the person who reviews the scores and the actual work. |
| `build-unit-plan-from-sources` | Tie school requirements and learner details to the supplied documents. |
| `refresh-forecast-and-plan` | Separate hiring from cash and clarify sensitivity and scenario triggers. |
| `build-and-deploy-internal-apps` | Clarify when to review access and distinguish the three audiences. |
| `build-personal-onboarding-plan` | Make it clear that saved completion records persist between visits. |
| `collect-and-schedule-team-requests` | Ask for the names of creative team members and reviewers. |

The Thai cover now describes reusing a workflow. The Thai missing-data message introduces the executable command already shown on screen.

## Verification

- Reparsed all 121 cached official pages and matched the source inventory to the generated deck by slug and position. All 121 WEBP files decoded. The inventory SHA-256 over the sorted-key, compact UTF-8 case array is `ef2d52ab0c425426f6451a06bec40c59be2cb357491946ab9fd77a4da8dca445`.
- Reviewed 112 official prompts and nine English editorial fallbacks side by side with Thai. All 409 checked source-token occurrences, 311 paragraph breaks and 571 list entries were preserved. Every case has four workflow steps and a separate Human checkpoint in each language.
- `npm run data:build`, `npm test` (production build and 3 worker tests), `npx --no-install tsc --noEmit`, `node --check script.js`, nine Python scraper tests and `git diff --check` passed. The worker test now checks the generated slide sequence against the official inventory and verifies fallback membership independently of that sequence.
- Existing Playwright and Chrome checked the cover and all 121 cases in Thai and English at 1440×900 and 390×844, for 488 slide states. Checks included the 484 rendered prompts, prompt-drawer ends, 242 mobile slide ends, sources, images, keyboard navigation, direct hashes, the language toggle and contents search. Four empty-data states showed the recovery command inside the viewport. The complete mobile rerun passed after the preview server's log output was redirected.
- After the model labels were added, a separate 72-state check covered all 16 labelled cases and two unlabelled controls in both languages and sizes. The displayed values matched the official pages and the copy button returned the exact starter text. The helper and copy button were reachable without overlap.

| Screenshots | Thai | English |
| --- | --- | --- |
| Finance workflow, desktop | [Thai](th-desktop-track-bills-subscriptions-and-spending.png) | [English](en-desktop-track-bills-subscriptions-and-spending.png) |
| Finance checkpoint, mobile | [Thai](th-mobile-track-bills-subscriptions-and-spending-end.png) | [English](en-mobile-track-bills-subscriptions-and-spending-end.png) |
| Model and effort, desktop | [Daily brief](th-desktop-daily-work-brief-helper.png) | [PRD](en-desktop-draft-prds-from-sources-helper.png) |
| Model and effort, mobile | [PRD](th-mobile-draft-prds-from-sources-helper.png) | [Daily brief](en-mobile-daily-work-brief-helper.png) |
