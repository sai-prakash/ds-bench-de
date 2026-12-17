# Inclusion rules (all editions)

A design system is included in a country edition only if **all** of these hold on the verification date. Each decision is recorded in `editions/<country>/inclusion.md` with the date and evidence.

1. **Country.** The owning organisation is headquartered in that country, or the system is the country's public-sector system (for example a government design system).
2. **Public.** The documentation is publicly reachable without sign-in.
3. **Installable.** A public package (npm or equivalent) installs into a fresh project for at least one supported entry point: React or Web Components.
4. **Maintained.** At least one release in the 12 months before verification.
5. **Licence permits it.** The package licence allows installation and use for evaluation. Brand assets with separate terms (fonts, logos, icons) are handled per system and noted.
6. **Pinnable.** An exact version can be pinned for the whole edition. Pre-release (beta) pins are allowed but flagged in results.

Tooling (MCP server, CLI, agent skills) is **not** required for inclusion. Systems without it get C2 = C1 and are tagged `NO_TOOLING`.

## Baselines

Every edition includes the same two unranked baselines: `raw-html` (floor) and `shadcn-ui` (reference). They anchor scores across editions.

## Exclusions

A system is excluded, with the reason recorded, if it fails any rule. Excluded systems can be re-checked at the next edition, or on request by PR with evidence.

## Right of reply

Maintainers of every included system receive their results at least 7 days before publication. Replies are published alongside the results.
