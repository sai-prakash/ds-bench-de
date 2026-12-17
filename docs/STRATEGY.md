# ds-bench strategy

Draft 1 · 18 Dec 2026 · Maintainer: Sai Prakash

**ds-bench** is a public, reproducible index of how well coding agents build with the world's public design systems, published one country at a time. Germany is the first edition.

---

## 1. Thesis in one paragraph

Every design-system team now has a new user, the coding agent, and is spending money to serve it: MCP servers, llms.txt, agent skills, AI-readiness checklists. Nobody can say, with public and repeatable evidence, **which of those investments change what agents actually build**. ds-bench answers that for real public design systems. The same tasks run under three conditions: no help, docs, and the system's own agent tooling. The outputs are measured, and the difference is published. It ranks **design systems and their tooling**, not models. It runs country by country, so each edition is a launch, a set of maintainers who care, and a network.

---

## 2. Where it stands today (honest audit)

| Area | State |
|---|---|
| Method | Strong on paper: conditions C0/C1/C2, tiers T0–T4, threats doc, inclusion decisions (`docs/method.md`, `docs/threats.md`, `editions/de/inclusion.md`). |
| Tasks | 12 tasks designed; **only T01 exists in the repo**. T02–T12 lived in a cloud-session workspace (`/home/workdir/...`, commit 73e441c) that was never pushed and no longer exists. Treat them as lost and re-write them from the titles. |
| Scorers | Legacy T0–T3 scorer sources exist; characterised by tests, not validated. |
| Harness / generation | None in the repo. No model has generated anything yet. |
| Feasibility | P1 spike: SAP UI5 and raw HTML install, build and render in CI with Playwright + axe (`docs/p1-feasibility.md`). |
| Systems | 5 German systems + 2 baselines with pinned manifests. |
| `main` branch | **Out of date and misleading:** its README points to a "leaderboard" of synthetic fixture numbers, and its CI runs scripts that don't exist. The recovery branch is honest. Fix `main` before anyone important looks. |
| Results | None. Three months since the last real progress on results. |

**Diagnosis:** the problem isn't ideas or rigour. The recovery protocol (P0–P7, no public scores before P7) is more rigorous than any competitor's, but it has no path to a first result in weeks. Rigour has to serve shipping. Keep the rigour that protects credibility and drop the gates that only delay.

---

## 3. The landscape (Dec 2026)

| Who | What it is | Ranks | Public results | Gap it leaves |
|---|---|---|---|---|
| **21st.dev Design System Bench** (v1, 16 Nov 2026) | Agents get a real product repo + short ticket; scores share of the human's DS components the agent reused. 6 OSS products (Supabase, PostHog, Cal.diy, Trigger.dev, Polar, Plane), 20 tasks, 14 models, 280 runs | **Models** | Yes | Ranks models, not systems. One run per task (they say only ~10-point gaps are reliable). Doesn't check the code builds. No docs/MCP conditions. https://21st.dev/benchmarks/design-system |
| **Open Design System Bench** (christophhdesign, MIT, ~99★, v1.3 Oct 2026) | Plug-in harness: run agents against *your* library; context levels none → AGENTS.md → skills/docs (MCP "reserved for next phase"); 6 weighted dimensions; static `audit` AI-Readiness Score; CLI incl. `leaderboard`, `ci` | Your own system | **No** published results | A tool, not an index. No cross-system public data, no MCP condition yet. Southleft uses it with clients. https://github.com/christophhdesign/open-design-system-bench |
| **Static readiness checklists / scorecards** | Southleft scorecard, Smashing "DS ARC" (Dec 2026), Headway's 5 levels, AI-Ready Design System Index, zeroheight's agent jobs, Knapsack evals | Self-assessed | Some single audits | Nobody checks whether a checklist score **predicts** agent behaviour. |
| **Vendor tooling** | Storybook MCP + Chromatic-hosted MCP; Supernova's MCP; **SAP** (UI5 MCP, UI5 Web Components MCP, Fiori MCP); **Siemens** (iX MCP, Element MCP); DB UX (MCP + CLI) | n/a | Vendor anecdotes | **No independent evidence that these MCP servers improve output.** |
| **Generic agent-readiness** | Factory.ai "Agent Readiness" for repos | Repos | Product | The word "agent-readiness" is taken commercially. Don't try to own the word; own the evidence. |
| Academic web/UI benchmarks | Design2Code-style, VISTA (2026), etc. | Models | Papers | Not design-system adherence. |

### The open gap ds-bench takes

1. **A public, cross-system index.** Real public design systems, the same tasks, published results, repeated over time.
2. **The tooling question.** Do docs and **official MCP servers** change what agents build, and by how much? (C0 → C1 → C2.) SAP and Siemens have shipped MCP servers; no one has independently measured them. This is the headline question.
3. **The meta-question.** Do static AI-readiness scores (ODSB's `audit`, checklists) predict measured behaviour? Showing where checklists are right and wrong puts you above the checklist crowd.
4. **Country editions.** Nobody organises this by country. It gives repeated launch moments and local communities.

**Positioning line:** *ds-bench measures whether the things design-system teams build for AI actually work.*

---

## 4. Build vs reuse (decide in week 1)

Rebuilding a harness from scratch is the slowest path to a first result, and a mature MIT harness exists.

**Option A — reuse Open Design System Bench as the runner** and build ds-bench as the index on top: protocol, pinned editions, C2 (MCP) condition, browser/axe tier, reports, longitudinal data. Contribute the MCP context level upstream (it's on their roadmap). Benefits: weeks saved, an ally instead of a competitor, credibility in the DS-evals community.

**Option B — own harness** (as the recovery plan assumes). Full control. Months, not weeks.

**Recommendation: A, if a 2-day spike passes.**
- ODSB runs one UI5 task end to end in a pinned environment.
- It can take our C0/C1/C2 inputs.
- Its graders can be checked against our T01 known-good and known-bad fixtures.
- Its licence and dependencies are clean.

If the spike fails, fall back to B with a thin runner (Claude Code headless, fixed tools) and our tier scorers. Either way, review the source before reuse (security, licences), as `docs/p1-feasibility.md` already requires.

Reach out to the ODSB author early: say what ds-bench is and offer the MCP-level contribution.

---

## 5. What we build

### v0.1 "First light" (target: end of Jan 2027)
- **Systems:** SAP UI5, Siemens iX, DB UX. All three ship agent tooling, so C2 is meaningful. Plus baselines raw-html (floor) and shadcn/ui (reference).
- **Tasks:** T01 sign-in, plus 2 rebuilt tasks (T03 data table, T04 confirm dialog then toast). These cover forms, data and feedback.
- **Conditions:** C0, C1, C2.
- **Model:** one pinned Claude model via headless agent; one non-Anthropic model if budget allows.
- **Runs:** N = 5 per cell. Report the mean with a 95% CI; publish every run.
- **Scored:** T0 builds, T1 component use and hallucination, T2 tokens vs hard-codes, T3 browser checks + axe + keyboard. T4 (judge) is reported separately and marked experimental until calibrated.
- **Deliverables:**
  - Results page
  - One report card per system: what helped, what didn't, top 3 fixes
  - Launch essay
  - Raw run archive

**Budget sanity check:** 3 systems × 3 tasks × 3 conditions × 5 runs = 135 cells. ODSB estimates about $1.50 per cell, so roughly $200, plus baselines.

### v0.2 (Feb–Mar)
- Add Telekom Scale and Porsche to complete the DE edition.
- Rebuild tasks to 6.
- Calibrate the judge against human ratings (target κ ≥ 0.6).
- Add a second model.
- Add the static-vs-behaviour analysis (meta-question).
- `ds-bench run --system ./my-ds` for private systems (or the ODSB path).

### v1.0 (Q2 2027)
- DE edition complete; second country edition (UK or US).
- Re-runs on each major model or design-system release.
- Public data API and a GitHub Action that fails a design-system release if agent results regress.

### Explicitly not now
Many countries at once, a hosted SaaS, a model leaderboard (21st owns that), Figma/design-side evaluation.

---

## 6. How we build

- Work in Claude Code on the Mac; the repo is the source of truth, and every decision goes in `docs/`.
- **One vertical slice first:** one system × one task × one condition, end to end (generate → build → render → score → report), before widening anything.
- CI runs scorer tests and a fixture smoke test on every PR; paid generation runs only by manual dispatch with a budget cap.
- Every run writes a run record (section 9), so nothing is re-run to answer a question about past runs.
- Weekly cadence: Mon plan → Thu build check → Fri write-up (one public post).

---

## 7. How we know we're thinking right (validity)

| Risk | Guard |
|---|---|
| Score doesn't measure what we claim | Each tier's claim is written down. Known-good reference solutions must score at the top and known-bad fixtures at the bottom; 21st uses "the human's change scores 100" the same way. |
| Judge is wrong | T4 is reported separately until calibrated against two human raters (κ ≥ 0.6); disagreements are published. |
| Noise read as signal | N = 5, CIs, a minimum detectable difference stated on the results page; no ranking claims inside the noise band. 21st says one run per task only resolves ~10-point gaps. |
| Harness changes the result | Fixed harness, tools and prompts per edition. 21st saw the same model score 69 vs 80 in different harnesses, so the harness is part of the edition. |
| Cherry-picking | Pre-register hypotheses and analysis in `editions/de/PREREG.md` before paid runs; publish every run, including failures. |
| Contamination | Leakage check on task text; prefer tasks not copied from vendor examples. |
| Unfair to a system | Pinned versions, official setup docs only, maintainer preview with right of reply, documented errata. |
| Our own blind spots | Two external reviewers before launch: one design-system maintainer, one evals person. |

**Kill criteria** (write them down now): if C0 → C1 → C2 differences are inside the noise for every system at N = 5, the headline becomes "docs and MCP don't measurably help yet". That is still a publishable finding, so don't fish for a different metric.

---

## 8. How we know it's complete

- **Coverage matrix** (`docs/coverage.md`):
  - Task archetypes: form, table, feedback, navigation, layout, data viz
  - Component categories hit
  - States: empty, error, loading, success, disabled
  - Locale
  
  Every task maps to cells, and gaps are visible.
- **Traceability:** every task spec line → a check in `checks.json` → a scorer → a result field. A validator fails CI if a spec requirement has no check.
- **Definition of done for an edition:**
  - All included systems × tasks × conditions run at N = 5
  - Reference fixtures pass
  - Pre-registration followed
  - Every system's maintainers contacted
  - Report and data published
  - Errata process live

---

## 9. Evidence and data

Each run record holds:
- Edition and system
- Pinned package versions + lockfile hash
- Docs-snapshot hash (C1)
- MCP server version (C2)
- Model ID, harness version, prompt hash
- Raw output files, build log, screenshots, axe JSON
- Per-tier scores, cost, tokens, wall time

Publishing rules:
- **Licences:** code MIT; results and run records CC BY 4.0.
- Vendor docs and packages are not redistributed. Store source URLs + hashes, as `docs/p1-feasibility.md` already requires; check each site's terms before scraping, and prefer versioned docs from the licensed repos.
- A data card per edition: what's in it, known limitations, how to reproduce.
- **Reproducibility claim:** anyone with the pinned environment and an API key gets results within the stated CI.

---

## 10. When design systems change

- **Editions are snapshots.** "DE 2027.1" pins every package, docs snapshot and MCP version. Published numbers never change silently.
- **MCP version tracks the design-system version.** Siemens publishes iX MCP packages matched to each iX version, so C2 pins both together.
- **Re-run triggers:**
  - A major design-system release
  - A new or changed MCP server
  - A new frontier model
  - A maintainer request (PR with the new pin)
- **Longitudinal view:** show each system's result across editions. "Agent results after SAP's MCP 0.2" is a story DS teams will share.
- **Deprecations and breaking changes:** record them in the edition changelog; a system that no longer installs is marked, not dropped silently.

---

## 11. Why it's valuable to people

| Who | What they get | Delivered as |
|---|---|---|
| Design-system teams | Evidence of whether their docs and MCP work, and the top fixes | Report card per system; private run on their own system |
| DS leads and execs | A number to justify (or stop) AI-tooling spend | Edition report, longitudinal chart |
| Product teams choosing a system | Which system agents handle well | Results page |
| Tool builders (Storybook, Supernova, MCP authors) | Independent measurement of their category | C2 results, open data |
| Researchers | A reproducible dataset | CC BY data + harness |

---

## 12. Distribution and community

- **Maintainer preview:** 7 days before publication, each team gets its report and a right of reply. Replies are published with the results.
- **Launch:** README-first repo, results page, launch essay, LinkedIn series, Hacker News and frontend communities, design-systems Slack/Discord groups; tag maintainers only after the preview.
- **Editions as moments:** each new country gets its own launch, ideally with a local co-maintainer.
- **Cadence:** re-run posts on major model releases; a yearly "State of design systems for agents" report.
- **Contributors:** "add your country's systems" issue template; inclusion rules make it reviewable.

---

## 13. Risks and guardrails

| Risk | Guardrail |
|---|---|
| Contributor IP | Contributions must be the contributor's own work with the right to license it; no proprietary code, prompts or data from any employer. |
| Maintainer time | One vertical slice at a time; weekly scope check; v0.1 is three systems, not seven. |
| Unfair ranking or angry vendor | Pinned, documented setup; maintainer preview; errata; rank only outside the noise band. |
| Trademarks and docs licences | Names only, no logos; "not affiliated" notice; no redistributed docs. |
| Being scooped (21st adds system ranking; ODSB publishes results) | Speed to v0.1 + the C2 tooling question + collaboration with ODSB. |
| Cost overrun | Budget cap per dispatch; smoke profile first. |
| Gate paralysis (what stalled Sep–Dec) | Gates exist only where they protect credibility (pinning, prereg, preview); everything else is iterative. |

---

## 14. Six-week plan

| Week | Build | Learn | Share |
|---|---|---|---|
| 1 (22–28 Dec) | Fix `main` honesty; ODSB spike; decide A/B; write PREREG; rebuild T03, T04 specs | Benchmark validity, pre-registration | Post: why I'm building ds-bench (the question, not results) |
| 2 (29 Dec–4 Jan) | Vertical slice: UI5 × T01 × C0 → scored | Harness design, sandboxing | Post: what "an agent used the design system" actually means |
| 3 (5–11 Jan) | C1 docs snapshots + C2 MCP for UI5, iX, DB UX; reference fixtures | Retrieval, MCP | Post: what SAP's and Siemens' MCP servers expose (descriptive, no scores) |
| 4 (12–18 Jan) | Full v0.1 run (135 cells), CIs, report cards | Statistics, CIs | Nothing public; maintainer preview goes out |
| 5 (19–25 Jan) | Revisions from preview; results page; essay | Writing for impact | **Launch v0.1** |
| 6 (26 Jan–1 Feb) | Triage feedback; plan v0.2; talk proposals | — | Follow-ups, replies, portfolio hero panel |

---

## 15. Open decisions

1. Build vs reuse: approve the ODSB spike.
2. Budget: API spend cap for v0.1 (suggest $300).
3. Rename the repo to `ds-bench` (GitHub redirects the old URL; update portfolio links).
4. Merge the honest recovery state into `main`.
