# ds-bench · Germany edition (DE)

First ds-bench edition: public design systems from German organisations.

| System | Owner | Entry | Agent tooling (C2) | Pin |
|---|---|---|---|---|
| SAP UI5 Web Components | SAP | React | UI5 Web Components MCP server | `systems/de/sap-ui5` |
| Siemens iX | Siemens | React | iX MCP server (version-matched to iX) | `systems/de/siemens-ix` |
| DB UX Design System | Deutsche Bahn | React | MCP + CLI | `systems/de/db-ux` |
| Porsche Design System | Porsche | React | to be verified | `systems/de/porsche-ds` |
| Telekom Scale | Deutsche Telekom | React proxy (to re-pin to Web Components) | none (`NO_TOOLING`); open beta | `systems/de/telekom-scale` |

Baselines (unranked): `systems/baselines/raw-html`, `systems/baselines/shadcn-ui`.

- Inclusion decisions and rejected candidates: [inclusion.md](inclusion.md)
- Rules: [../../docs/inclusion-rules.md](../../docs/inclusion-rules.md)

## Plan

- **v0.1:** SAP UI5, Siemens iX, DB UX × 3 tasks × C0/C1/C2 × N = 5.
- **v0.2:** adds Porsche and Telekom Scale.

Before any paid run, write `PREREG.md` in this folder: hypotheses, metrics, analysis and kill criteria. See [../../docs/STRATEGY.md](../../docs/STRATEGY.md).

## To verify before v0.1

- Telekom Scale: the React proxy package is deprecated upstream in favour of the custom elements directly; re-pin to `@telekom/scale-components`. Check brand-asset terms (fonts, icons).
- Porsche Design System: check for agent tooling.
- Re-verify all pins; the last verification was 2026-09-01.
