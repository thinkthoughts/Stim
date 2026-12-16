# RLT-STIM-001 — Circuit-to-Detector-Error-Model Correspondence Roadmap

**Status:** ROADMAP / NOT_RUN (December 15, 2026)  
**Fork:** https://github.com/thinkthoughts/Stim  
**Upstream:** https://github.com/quantumlib/Stim  
**Baseline before roadmap:** `ffe0d043598ed5df0851a3e6b4920359a23fafbd` (`main`)  
**Proposed research branch:** `rlt-stim-001`  
**Research objective:** Independently test and, where tractable, formalize the correspondence between stabilizer circuits, their detector error models (DEMs), and the downstream structural checks used in Emlint and Emlint Bench.

## Boundary of the claim

Stim is a high-performance simulator and analyzer for stabilizer circuits, with Python, command-line and C++ interfaces. Its `Circuit.detector_error_model()` converts noisy circuits to DEMs, and optional decomposition maps some hyper errors to graphlike components. This work targets a **small, explicit, pinned subset** of that interface, not overall simulator correctness or physical hardware accuracy.

Stim's own README excludes non-Clifford circuit operations and restricts the built-in circuit noise and feedback model. Do not extrapolate beyond those domains. Do not equate a valid DEM, an Emlint PASS, decoder performance or a measured logical-error rate with proof of circuit semantics.

## Primary source interfaces

- [Circuit syntax](https://github.com/quantumlib/Stim/blob/main/doc/file_format_stim_circuit.md)
- [Detector error model format](https://github.com/quantumlib/Stim/blob/main/doc/file_format_dem_detector_error_model.md)
- [Python API](https://github.com/quantumlib/Stim/blob/main/doc/python_api_reference_vDev.md)
- [Supported gates](https://github.com/quantumlib/Stim/blob/main/doc/gates.md)
- [Developer documentation](https://github.com/quantumlib/Stim/blob/main/doc/developer_documentation.md)

## Work packages

### RLT-STIM-001A — Baseline and executable contract

Pin the exact revision, build inputs, compiler/OS, Python version, Stim package version, and test commands. Inspect the repo's native and Python tests; execute a bounded clean replay of the established test suite or an explicitly justified subset. Enumerate the `detector_error_model` options and the documented normal/decomposed representation. Record exact outcomes and limitations.

**Gate:** reproducible tests plus a manifest, or explicit BLOCKED entries for unavailable dependencies. No result is asserted yet.

### RLT-STIM-001B — Minimal independent reference model

Define small reference cases in an independent representation: detector/observable parity signatures, independent stochastic Pauli faults, and XOR cancellation. Manually or independently derive expected DEM outcomes for simple one- and two-qubit Clifford circuits with measurement, reset, noise and detectors. Preserve the distinction between reference sample, stochastic events, and detector declarations.

**Gate:** exact expected signatures and probabilities specified before comparing to Stim output.

### RLT-STIM-001C — Differential and metamorphic replay

Compare independent expectations with Stim-generated DEMs. Test gate conjugation, equivalent circuit refactorings, detector or observable relabeling, repeated instructions, REPEAT blocks, zero-noise limits and decomposed vs undecomposed mechanisms. Distinguish semantic equivalence from byte-identical representations; do not assume decomposition uniquely determines a graph. Record minimal counterexamples and negative controls.

**Gate:** independently adjudicated output for every recorded case, without silently treating unsupported/inconclusive transformations as passes.

### RLT-STIM-001D — Formal proof bridge

For a bounded subset, formalize parity propagation and relevant Clifford/Pauli semantics in Lean. State the assumptions connecting Stim's circuit language and DEM semantics. Verify the Lean proofs with the RLT kernel and independent checker where supported; the theorem-to-implementation correspondence remains a distinct obligation.

**Gate:** a replayable theorem and an explicit mapping between written circuit, generated DEM and mathematical statement—or the precisely recorded blocker.

### RLT-STIM-001E — Cross-repository evidence

Use exact artifact hashes to compare Stim outputs against Emlint/Emlint Bench behavior and selected qLDPC Challenge circuits. Keep all versions pinned. Present any differences at the correct interface layer; do not attribute every downstream warning to Stim. Publish counts, raw disagreement rows and reproducible commands. Contact upstream only about independently confirmed, narrow issues.

**Gate:** reviewer can reproduce claimed results without reconstructing unspecified local state.

## RLT reporting contract

- **Convention:** specified stabilizer circuit language, Clifford/Pauli noise model, detector, observable and independence assumptions.
- **Written expression:** exact circuit/DEM input bytes and versioned software interface.
- **Proved relationship:** scoped Lean theorem(s), independent oracle and their explicit correspondence limitations.
- **Physical record:** actual commands, runs, logs, exit codes, input/output hashes and machine resources.

Verdicts are **PASS**, **FAIL**, **BLOCKED**, **INCONCLUSIVE**, **NOT_RUN**. Track separately the outcome of native tests, independent oracle comparisons, formal kernel verification, source-to-theorem correspondence, and upstream acceptance.

## Evidence tree (proposed)

```text
research/rlt-stim-001/
  README.md
  manifest.json
  tools.txt
  circuits/
  dems/
  oracle/
  lean/
  mutations/
  logs/
  results.jsonl
  SHA256SUMS
  REPORT.md
```

The top of REPORT.md must contain pinned commit/toolchain versions, verdict rules, per-kernel counts, and the verbatim disagreement list. This tree is **not yet created**.

## Immediate next action

Begin 001A with a small deterministic circuit-to-DEM test subset before attempting native C++ internals. Coordinate this with RLT-EMLINT-001 and RLT-EMLINT-BENCH-001 so artifact versions and expectations are traceable across all three repositories.

**Attribution:** Stim is upstream software by Craig Gidney and contributors. This roadmap proposes independent RLT research and implies neither a discovered defect nor upstream endorsement.
