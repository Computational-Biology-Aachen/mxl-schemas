# ADR 0016: Scenarios Continue From Other Scenarios (`from`)

**Status:** Proposed (schema change lands with MxlPy #288 Phase 0)
**Scope:** `$defs/scenario`, `$defs/scan` in `v0/analysis.schema.json`; `tests/analysis.fixtures.json`

---

## 1. Context

Analysis files ([ADR 0012](0012-analysis-files.md)) are being used as the one description of what to run that both MxlPy and mxlweb-core execute, including as the conditions of fits and experimental designs. Many scenarios start from the same state: a shared pre-equilibration, or a time course that later conditions continue from with different inputs. Scenarios are independent today, so each repeats its `pre` runs and a tool computes the shared part once per scenario.

## 2. Decision

A scenario or scan may name another scenario in `from`. It then starts from that scenario's **final state**: time, variables and every parameter value after its `pre` runs and its `simulate` / `stages`.

- The continuing scenario may set `parameters` and `initial` (applied at the start; `initial` on a variable is a bolus), and may have its own `pre`, `simulate` / `stages`.
- It may not have `edits`: continuing needs the same model structure. A different structure is a separate scenario.
- `from` chains must not form a cycle; `from` must name a scenario of the same analysis.
- The referenced scenario's recorded output is not repeated in the continuing scenario; output times count on from the referenced scenario's final time, as with `stages`.

## 3. Rationale

**Explicit, not detected.** Tools could find identical prefixes by comparing scenarios, but that needs a canonical comparison in every language. Naming the prefix makes the shared work visible to the reader and to every tool, and also expresses continuation after a recorded time course, which comparison cannot.

**No edits across `from`.** A shared prefix is only reusable when the model it ran on is the same; allowing edits would make `from` mean "copy the settings" for some scenarios and "continue the state" for others.

## 4. Consequences

- Executing tools run a referenced scenario once and branch from its final state; per-scenario results must not depend on whether a tool shares the prefix or reruns it.
- Fits and designs in MxlPy / mxlweb-core can name scenarios as their conditions; fitting stays out of this format ([ADR 0012](0012-analysis-files.md)).
- Cross-tool fixtures need a `from` case with a bolus and a parameter change.
