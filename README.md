# ds-bench

**Do the things design-system teams build for AI actually work?**

ds-bench is an open, reproducible index of how well coding agents build with public design systems. The same tasks run under three conditions:

- **C0:** the agent is only told which system to use
- **C1:** C0 plus that system's public docs
- **C2:** C1 plus the system's own agent tooling, such as an official MCP server

Outputs are built, rendered and scored, and the difference is published. It ranks **design systems and their tooling**, not models.

Results are published **one country at a time**:

| Edition | Systems | Status |
|---|---|---|
| [Germany (DE)](editions/de/README.md) | SAP UI5, Siemens iX, DB UX, Porsche Design System, Telekom Scale | In preparation |

## Status

**No results yet.** This repository holds the method, tasks, pinned system manifests and feasibility work. Historical fixture numbers in `reports/` are synthetic diagnostics, not measurements. See [STRATEGY](docs/STRATEGY.md) for the plan, [method](docs/method.md) for the protocol and [threats](docs/threats.md) for known limitations.

## Layout

```
systems/<country>/<system>/   pinned manifest, equivalence map, docs-snapshot notes
systems/baselines/            raw HTML (floor) and shadcn/ui (reference), never ranked
editions/<country>/           scope, inclusion decisions, pre-registration, reports
tasks/                        task specs, checks and rubrics (locale-aware where needed)
eval/                         tier scorers and weights
docs/                         strategy, method, threats, inclusion rules, recovery evidence
```

## Recovery and feasibility

See [recovery plan](docs/recovery.md) and [P1 feasibility](docs/p1-feasibility.md). In a disposable checkout with Node 22:

```sh
npm test                                  # legacy scorer characterisation only
node scripts/preflight.mjs > preflight.json
```

A zero exit is not benchmark readiness. Neither command calls paid model APIs.

## Inclusion

How systems get in, per country: [docs/inclusion-rules.md](docs/inclusion-rules.md).

## Licence

Code: MIT. Published results and run records will be CC BY 4.0. Vendor packages and documentation are not redistributed. Not affiliated with any design-system owner.
