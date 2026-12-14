# Bilingual deck review, 14 December 2026 (Bangkok)

The [official catalog](https://learn.chatgpt.com/use-cases/all) and all 121 detail pages retained their case order, titles, canonical URLs and primary starter prompts.

## Official changes

Eleven starter sections changed the model label from GPT-6.2 Astra to GPT-6.3 Astra. Their reasoning effort stayed the same. These cases are `generate-slide-decks`, `draft-prds-from-sources`, `discover-protein-folding-architectures`, `target-prioritization`, `scrna-seq-post-count-qc`, `cfo-board-reporting-pack`, `scenario-tradeoff-model`, `zoom-meeting-follow-ups`, `synthesize-research-evidence`, `revise-lesson-package`, `code-migrations`. [Example on OpenAI Learn](https://learn.chatgpt.com/use-cases/generate-slide-decks)

The [API migration workflow](https://learn.chatgpt.com/use-cases/api-integration-migrations) now directs readers to compare the two Astra versions and identify prompts to adjust. Both slide languages reflect this step. The other five model-and-effort pairs still specify Luna.

Among 112 linked documentation and help URLs, 107 returned content across 89 destinations. Two optional pages returned 404, two links led outside the documentation domains, and one linked to private settings. Among 35 linked OpenAI GitHub URLs checked separately, seven optional example links returned 404.

## Thai editorial corrections

| Case | Clarification |
| --- | --- |
| `new-hire-onboarding` | Prepare tracker updates and welcome plans as drafts for approval. |
| `automate-security-reviews-in-github-cloud` | Severity thresholds determine which findings are reported. |
| `monthly-business-review-narrative` | Identify what changed since the forecast was prepared. |
| `dashboard-builder-monitor` | Ask for the KPI hierarchy. |
| `variance-driver-bridge` | Direct questions to the people responsible for the variances. |
| `finance-model-cleanup` | Identify the precise cells or tabs that finance owners should review. |
| `create-classroom-materials-pack`, `revise-lesson-package` | Student handouts can include reading material as well as exercises. |
| `organize-semester-workspace` | Archive duplicate items without prescribing a folder name. |
| `verified-operations-workflows` | Run a dry run when the operation supports it. |

## Verification

Compared all 121 English and Thai starters, including nine editorial fallbacks. Confirmed four steps and a checkpoint in both languages. The generated deck preserved 409 checked literal token occurrences, 311 paragraph breaks, and 571 list entries.

The data build, production build, three Node tests, nine Python tests, TypeScript check, JavaScript syntax check and Git whitespace check passed.

Chrome covered the cover and all 21 changed use cases in Thai and English, at 1440 × 900 and 390 × 844 (88 slide states). Checks included prompt contents and scroll ends, mobile checkpoint visibility, source links, images, clipping, overlap, language toggling, search and keyboard navigation. An additional 72 checks covered model labels, copy behavior and pages without model settings.

- [th-desktop-api-integration-migrations](th-desktop-api-integration-migrations.png)
- [en-mobile-api-integration-migrations-end](en-mobile-api-integration-migrations-end.png)
- [th-desktop-generate-slide-decks-helper](th-desktop-generate-slide-decks-helper.png)
- [en-mobile-draft-prds-from-sources-helper](en-mobile-draft-prds-from-sources-helper.png)
- [th-mobile-new-hire-onboarding-end](th-mobile-new-hire-onboarding-end.png)
- [en-desktop-new-hire-onboarding](en-desktop-new-hire-onboarding.png)
