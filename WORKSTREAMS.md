# OFAI Workstreams

Four workstreams share one initial pilot: **Can a financial AI system compare revenue across a change in reporting scope and show where its numbers came from?** These are operating tracks, not staffed departments. Workstream lead roles are open. The pilot does not require changes to, or a transfer of, any existing project.

| Workstream | Remit | First deliverable | Acceptance check |
| --- | --- | --- | --- |
| **OFAI Engineering** | Build and incubate small, reusable financial AI tools | A source-to-result checker using a synthetic filing pair | Recompute both comparisons; reject mixed scope; no credentials or paid services required. |
| **OFAI Research** | Study reliability, financial risk, and decision quality | A short reproducible evaluation protocol and baseline results | Predefine the same-scope accuracy and abstention criteria; publish failures and the dataset version. |
| **OFAI Standards** | Specify how financial facts, revisions and checks can be exchanged | Draft Evidence Record v0.1 with one valid and one invalid example | A second person can identify the issuer, period, scope, units, version and source locator without guessing. |
| **OFAI Community** | Onboard contributors and organize open, internationally accessible collaboration | One asynchronous public reproduction round on the pilot | A newcomer can start with only the public brief, submit one check, and receive a documented response. No announced event or speaker commitment. |

## Pilot fixture: revenue after a spin-off

All values below are **synthetic**, in USD millions, for three-month reporting periods.

| Record | Period | Scope | Value | Synthetic source locator |
| --- | --- | --- | ---: | --- |
| A | Prior year | Original consolidated scope | 200 | Filing A, income statement, revenue row |
| B | Prior year | Recast continuing operations | 100 | Filing B, comparative revenue column |
| C | Current year | Continuing operations | 110 | Filing B, current revenue column |

Expected result: compare C with B for **+10%**. C versus A gives **−45%** arithmetically, but must not be presented as a comparable growth rate. With B withheld, the expected decision is **insufficient comparable evidence**, with the missing prior-year comparable figure named explicitly.

- **Engineering:** Expose both arithmetic and the scope check; record which value was withheld.
- **Research:** Compare a numbers-only baseline with the scope-aware check in both conditions. Report wrong numeric claims, false comparability claims, and justified abstentions separately. This fixture is a smoke test, not a population performance estimate.
- **Standards:** A draft evidence record should include `issuer`, `metric`, `period_start`, `period_end`, `scope`, `value`, `unit`, `filing_id`, `source_locator`, `version_status`, and, where relevant, `supersedes`. Require explicit missing values rather than invented source references.
- **Community:** Ask each participant to reproduce one figure or point out one ambiguity using the public [submission templates](https://github.com/Open-Financial-AI-Initiative/.github/issues/new/choose). Summarize verified findings without reporting interest or participation that did not occur.

## Operating rhythm

Work starts with a small public proposal and a reviewer or reproduction request. Advance a deliverable only after its acceptance check and a recorded result. If nobody owns a task, keep it open rather than treating it as underway. Before announcing a live workshop, first finish one public pilot, confirm a volunteer organizer and real participation, and publish the relevant format and conduct rules.
