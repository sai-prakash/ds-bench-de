# Tasks (frozen)

Do not add or remove without a changelog entry.

| Id | Title | Status on GitHub |
|----|-------|------------------|
| T01 | Sign-in form with validation and error states | spec + checks + rubric pushed |
| T02 | Settings page with sections, toggles, save/cancel | local commit 73e441c |
| T03 | Data table with sorting, pagination, row selection | local commit 73e441c |
| T04 | Confirm dialog then toast | local commit 73e441c |
| T05 | Dashboard with 4 KPI cards and filters | local commit 73e441c |
| T06 | 3-step wizard | local commit 73e441c |
| T07 | Notification centre | local commit 73e441c |
| T08 | Profile edit (file + date) | local commit 73e441c |
| T09 | Search with facets and async/skeleton | local commit 73e441c |
| T10 | Responsive nav (sidebar vs drawer) | local commit 73e441c |
| T11 | Country → region → city dependent fields | local commit 73e441c |
| T12 | Chart card with table fallback | local commit 73e441c |

**T02–T12 files are lost.** They lived in a cloud-session workspace (`/home/workdir/...`, commit 73e441c) that was never pushed and no longer exists. Rebuild them from the titles above as new work, and label them as rebuilt.

## Proposed

| Id | Title | Note |
|----|-------|------|
| T13 | Money-transfer form with review step | Locale-aware: the field set varies by edition (IBAN/BIC for DE and EU; routing and account number for US; sort code for UK), while the structure, states and checks stay the same. Also used for the portfolio hero demo. |

Locale rule: a task may vary its local field set per edition, but never its structure, required states or number of checks. Cross-edition comparisons use the shared checks only.
