# Money tools

UK pension, investment and tax calculators, rebuilt from the `rebuild-specs` folder. Each tool is one self-contained HTML file: no build step, no backend, no tracking. Inputs are saved in the browser's local storage only.

| Tool | Folder | Spec |
|---|---|---|
| Pension optimiser (Employee / Ltd director / Household) | `pension-optimiser/` | 01 |
| ISA & SIPP projection | `isa-sipp/` | 03 |
| Self Assessment estimator (2023/24–2026/27) | `self-assessment/` | 04 |

Every page has a **Spec test cases (live check)** panel at the bottom that re-runs its spec's test cases.

## Tax constants

All rates and thresholds sit in one labelled block near the top of each page's script (`TAX_YEARS`, `NI`, `PENSION`, `ISA`, `CT`), taken from `00-uk-tax-rules.md` (compiled November 2026). Items marked *verify* there — notably the 2026/27 dividend rates of 10.75% / 35.75% — should be checked on gov.uk.

## Viewing on your phone

The site is served with GitHub Pages from the `main` branch root. Open the Pages URL and add it to your home screen.

Not financial or tax advice.
