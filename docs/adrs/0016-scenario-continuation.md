# ADR 0016: Scenarios Continue From Other Scenarios (`from`)

**Status:** Accepted (schema since MxlPy #288 Phase 0; mxlweb-core executes it from #288 Phase 1)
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

Precisely (so that every tool gives the same numbers):

- **Stages.** A scenario's `stages` are recorded and returned, every stage concatenated in order. Each stage integrates on its own clock from 0 and only its output times are shifted by the previous stages' ends. At a stage boundary the earlier stage's end row (evaluated before the next stage's edits, i.e. pre-edit) wins and the later stage's first row is dropped, so a boundary time appears once. A `from` parent stays unrecorded in the continuing scenario: its rows belong to the parent's own result only.
- **Clock.** As with `stages`, every recorded run integrates on its own clock starting at 0 and only its output times are shifted by the offset (the referenced scenario's last output time). A model whose right-hand side uses `time` therefore sees local time in a continuing scenario, as it does in a stage. `pre` runs and steady states don't move the offset.
- **Rows.** A continuing scenario's result holds exactly its own output times; a first output time of 0 gives a row at the offset (the referenced scenario's last row is not dropped from the parent, nor repeated by default).
- **Values.** `param.<id>` / `init.<id>` in the continuing scenario's `parameters` / `initial` refer to the referenced scenario's final values, not to the model's defaults. `initial` sets a variable's absolute value. Initial assignments are not re-evaluated: the state is the referenced scenario's final state, with only the listed variables replaced. A root scenario resolves initial assignments after its `parameters`, as before.
- **Scoping.** A `pre` run's `set` applies to that run only and is not part of the final state handed on.
- **Structure.** The continuing scenario runs on the referenced scenario's final structure: its `edits` and those of its last stage.
- **Pure prefix.** A scenario without `simulate` / `stages`, in an analysis without a default `simulate`, records nothing but its final state (one row at the offset). An analysis-level `simulate` makes every such scenario a recorded run, including the ones others continue from.

## 3. Rationale

**Explicit, not detected.** Tools could find identical prefixes by comparing scenarios, but that needs a canonical comparison in every language. Naming the prefix makes the shared work visible to the reader and to every tool, and also expresses continuation after a recorded time course, which comparison cannot.

**No edits across `from`.** A shared prefix is only reusable when the model it ran on is the same; allowing edits would make `from` mean "copy the settings" for some scenarios and "continue the state" for others.

## 4. Consequences

- Executing tools run a referenced scenario once and branch from its final state; per-scenario results must not depend on whether a tool shares the prefix or reruns it.
- Fits and designs in MxlPy / mxlweb-core can name scenarios as their conditions; fitting stays out of this format ([ADR 0012](0012-analysis-files.md)).
- Cross-tool fixtures need a `from` case with a bolus and a parameter change.
