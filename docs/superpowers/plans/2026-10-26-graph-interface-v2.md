# Graph Interface V2 Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking. This proposal uses one implementer; parallel execution is not assumed or authorized by this plan.

**Goal:** Update pipeline and local loader code for inline geometry, precision-aware dates, complete QID assertion accounting, and population diagnostics. Verify with focused tests only; do not rerun the pipeline or regenerate data.

**Architecture:** Extend the existing model-to-graph exporter and shared validation helpers. Keep native source models immutable and preserve QID-level assertions with separate typed entity records. Update the local Agent compatibility layer so the new export can be tested without network or LLM calls.

**Tech Stack:** Existing Python environment, pytest, Shapely, GeoPandas/GeoParquet, JSON; installed Epoch CLI 0.5.2 for schedule computations. No new dependencies.

**Spec:** The owner's agreed change request in this conversation on 2026-10-26; its exact delivery requirements and unresolved decisions are recorded below. Existing contract: `docs/ENTITY_MODEL_TO_AGENT_GRAPH_S2T.md`, especially lines 60, 68-70 and sections 4-6. This plan proposes amendments where the owner has superseded the older model-only geometry and date metadata interfaces.

**Status:** Proposed; implementation has NOT started. Owner approval is required because execution exceeds 20 minutes. This plan is not approval to activate a relevance cutoff or push changes.

## Scope and approach

Use the existing exporter, date selection and geometry validator rather than create a second pipeline. An export-only implementation would leave the local Agent unable to validate the new date/geometry format; this plan includes the minimal local compatibility changes. All pipeline reruns, data exports and evaluations of existing datasets are excluded. Test functions may use small synthetic fixtures in temporary directories.

Deliver a reviewable code diff, focused test results, directly related interface documentation and a local code checkpoint. Implement future report/checksum generation where needed, but do not generate a delivery, diagnostics from project datasets, or a package. Never overwrite the existing 2026-10-24 JSON or ZIP. Preserve any genuine sources already supplied; no paragraph/citation acquisition or synthetic evidence is added.

## Global Constraints

- Retain `DD/MM/YYYY`; missing day or month is `01`, while original precision and calendar remain authoritative.
- Each non-null exported date has adjacent `<field>_precision` and `<field>_calendar` metadata at the same nesting level. Event dates stay in node attributes; relation dates stay on the relation.
- Precision tokens include `day`, `month`, `year`, `decade`, `century`, `millennium` where the source supports them. Unsupported finer/coarser source precision must produce an explicit exception report, never a fabricated day-level date or silently dropped assertion.
- Do not invent a missing year, fill absent event dates, or convert calendars without an agreed policy. Existing supported coarse-date and calendar-sensitive comparison rules remain in force.
- Export `geometry_wkt`; top-level `metadata.crs` is `EPSG:4326`, with longitude/latitude coordinates. Validate actual CRS before labeling. Use full-precision WKT; preserve accepted geometry rather than centroids.
- Preserve separate `QID::type` IDs, `wikidata_id`, synthetic IDs, aliases and original types. Relations retain bare-QID endpoints. Never pick a type winner or fan an assertion out across typed combinations.
- Record all ambiguous base assertion IDs and all candidate typed endpoints; do not silently drop the reported 1,985 cases. Recompute the count using an explicit definition; do not hard-code a count from another Agent's role rules.
- Reverse views retain `source_edge_id` and count as one source assertion.
- `MISC` can appear as `other` in the local loader's compatibility view only; retain original type and ID. No model reclassification.
- Keep paragraph text/citations excluded and disclose that limitation. Locations remain date-independent; do not implement the deferred composite spatial/event date behavior.
- No pipeline execution, fixed-10K or full-data rerun, graph export, dataset evaluation, delivery regeneration/packaging, source requests, matching/geocoding, installs, remote writes, deletions or history rewrites. Only focused code tests using small fixtures may execute changed functions.
- Final relevance removal is BLOCKED on an agreed measure, threshold and missing-score policy. This version measures/reports relevance only. Do not change the existing event selection threshold.

## Review Focus

1. A real 1 January date and a year-only date share display text: T2/T5 must distinguish their temporal coverage by precision.
2. A bare QID has multiple typed records: T4/T5 retain one assertion and expose every matching record, including relations without Agent role rules.
3. Geometry looks valid but has wrong/missing CRS or precision loss: T3 rejects unsupported CRS and verifies exact shape round-trip.
4. A date uses a non-Gregorian calendar, coarse precision or unsupported year: T2/T5 preserve metadata and either use existing approved comparisons or fail explicitly.
5. Synthetic entities, DATE mentions and zero-sized type groups affect denominators: T4 reports complete populations and explicit exclusions without divide-by-zero or duplicate typed-identity inflation.

## File responsibilities and interfaces

- `GG_Data/pipeline/graph_export.py`: keep `build_graph(...) -> tuple[dict, dict]` and `run(model_dir, metadata, output, *, dry_run=False) -> dict`; extend with validated geometry/mention inputs as keyword-only arguments. Preserve the existing raw `event_date_attributes(event) -> dict[str, str]` helper because model validation imports it.
- New `GG_Data/pipeline/graph_delivery_dates.py`: `relation_dates(row: dict) -> dict`, `event_dates(row: dict) -> dict`, `export_date_fields(field: str, native: dict) -> dict`. Reuse/move existing metadata extraction from `Agent/geo_agent/model_dates.py`; avoid an Agent-to-pipeline circular import. Native selection remains in existing helpers.
- `GG_Data/pipeline/graph_contract.py`: reuse `endpoint_index` and `load_geometries`; add only shared integrity checks needed by the new export.
- New `GG_Data/pipeline/graph_diagnostics.py`: `population_report(entities: list[dict], mentions: list[dict], relations: list[dict]) -> dict` and `typed_endpoint_report(nodes: list[dict], edges: list[dict]) -> dict`. Reports are pure functions and count base assertions once.
- `Agent/geo_agent/model_dates.py`: import/re-export shared native metadata functions as needed; consume exported precision/calendar without requiring a model join for new-format date filters. Keep legacy model-backed inputs supported.
- `Agent/geo_agent/graph_store.py`, `Agent/geo_agent/tools.py`: load inline WKT once, preserve typed candidates and original `MISC`, keep ordinary tool responses compact. Map GeoJSON remains separate.
- Delivery version/checksum code: reuse existing helpers if the exporter needs them; no packaging refactor or `final_package.py` change is planned. No release is built.
- Tests: `GG_Data/pipeline/test_graph_export.py`; new `test_graph_delivery_dates.py`, `test_graph_diagnostics.py`; existing `Agent/tests/test_model_dates.py`, `test_model_integration.py`, `test_tools.py`.
- Docs: directly related interface sections in `docs/ENTITY_MODEL_TO_AGENT_GRAPH_S2T.md` and `Agent/README.md`. No new delivery README/manifest.

## Owner, resources and dependencies

Codex owns T1-T7 and all task-local files/commands exclusively. Tasks run serially in one isolated worktree. Existing source artifacts are not processed. Verification uses small test fixtures; source data and published artifacts remain untouched. No cloud, browser, external Agent session, server or port is needed. Setup and verification are inside their owning tasks, not separate workstreams.

Execution order: T1 -> T2 -> T3 -> T4 -> T5 -> T6 -> T7. T3 and T4 are logically separable, but one implementer owns their shared exporter interfaces; no parallel speedup is assumed.

## Task 1: Isolate and establish baseline

**Estimate, minutes (optimistic / likely / pessimistic):** 5 / 8 / 12.
**Consumes:** main HEAD `269ab29aa35816dc4c58b36434444872badb2d85`, relevant tracked code and existing focused tests.
**Produces:** isolated branch, code baseline, baseline fixture-test results and known failures.

- [ ] Recheck Git/worktree state and create a sibling worktree on the agreed source baseline; do not modify the dirty main worktree or blindly copy untracked files.
- [ ] Resolve the existing Python environment, verify required packages are importable, and make no installations. If dependencies are absent, report the exact missing package.
- [ ] Record code/test versions. Inspect selected test setup before execution; exclude tests that load project datasets, invoke pipeline CLI entry points or create delivery artifacts.
- [ ] Run baseline: `D:\Projects\GeoAI\Agent\.venv\Scripts\python.exe -m pytest GG_Data/pipeline/test_graph_export.py Agent/tests/test_model_dates.py -q` from the isolated worktree with `PYTHONPATH` including that worktree and its `Agent` directory.
- [ ] Record failures separately from introduced regressions. Exit check: usable environment and verified inputs, or one exact blocker.

## Task 2: Precision-aware exported dates

**Estimate:** 15 / 25 / 45 minutes. **Depends on:** T1.
**Files:** date helper, exporter, focused date tests. **Produces:** shared native metadata functions and JSON date field serializer.

- [ ] Add failing tests: year `+1942-00-00T00:00:00Z` with precision 9 -> `01/01/1942` / `year`; month June with precision 10 -> `01/06/1942` / `month`; real 1 January with precision 11 -> same text / `day`; leap day, null date and retained calendar URI.
- [ ] Add tests that coarse and calendar-sensitive values retain source metadata or fail explicitly; mixed/ambiguous source precision must not be guessed. Preserve existing earliest-start/latest-end and multiple-point rules.
- [ ] Run the new focused tests and confirm they fail for the missing behavior, then implement `export_date_fields` and shared metadata extraction using existing native selection rules.
- [ ] Apply the serializer to event attributes and relation dates, including reverse views. Keep source model values unchanged; null dates do not receive invented precision.
- [ ] Re-run the date/export tests. Exit check: each exported date has validated precision/calendar and original source selection is unchanged. Commit only reviewed task files locally.

## Task 3: Inline validated geometry

**Estimate:** 10 / 18 / 30 minutes. **Depends on:** T2 for shared exporter integration; geometry semantics do not depend on dates.
**Files:** exporter, graph contract and export tests. **Consumes:** checked Geography references and GeoParquet. **Produces:** node `geometry_wkt`, global CRS and geometry validation report.

- [ ] Add failing tests for exact polygon/point round-trip, invalid/empty WKT source geometry, missing/wrong CRS, broken reference/checksum and unresolved place with no fabricated geometry.
- [ ] Reuse `load_geometries(..., required_crs="EPSG:4326")`; serialize accepted objects once with full coordinate precision. Join only through the approved Geography identity, not a name or related event.
- [ ] Verify `from_wkt(exported_wkt).equals_exact(original_geometry, 0)` for fixtures and record CRS verification. Reject conflicting WKT/legacy geometry rather than silently select one.
- [ ] Run focused export/geometry tests; commit reviewed task files locally. Exit check: accepted shapes survive unchanged, unresolved shapes remain absent and tests do not access or modify project data.

## Task 4: Ambiguous endpoints and population diagnostics

**Estimate:** 8 / 15 / 25 minutes. **Depends on:** T3 for final exporter report shape.
**Produces:** ambiguity report, entity/mention population report and relevance distribution; no removals.

- [ ] Add failing tests for one QID/two typed rows, both-endpoint ambiguity, reverse deduplication, isolated matched QIDs, repeated mentions, synthetic entities by type, DATE mentions without entity rows and empty denominators.
- [ ] Implement pure report functions. For every ambiguous base assertion list assertion ID, original QID endpoints and all candidate typed IDs; count relations and ambiguous endpoint occurrences separately.
- [ ] Entity denominators: all model entity records, plus a distinct-QID/SYN identity count to disclose typed duplicates. Mention denominator: all original mentions, with DATE/no-entity cases shown separately. Per-type percentages use their explicit type totals. Isolation is measured against base relations and is separate from identity resolution.
- [ ] Record scored/unscored entity populations and relevance distribution without selecting a cutoff. Preserve all input entities/mentions and the existing event gate.
- [ ] Run diagnostic/export tests; commit reviewed task files. Exit check: every input row and base assertion is accounted for, with no guessed typed assignment.

## Task 5: Local Agent compatibility and compact tool output

**Estimate:** 15 / 25 / 45 minutes. **Depends on:** T2-T4.
**Files:** local Agent date/store/tool modules and focused tests. **Produces:** deterministic new-format loader/filter compatibility, retaining legacy support.

- [ ] Add failing tests that new JSON loads without external geometry lookup, restores exact Shapely, validates CRS and rejects invalid WKT; retain legacy GeoJSON/model-backed support.
- [ ] Add date-filter tests: year-only 1942 can possibly overlap June or January, while exact 1 January does not overlap June; June-only dates cover their month. Unknown precision must not be inferred from day `01`.
- [ ] Add tests preserving source/calendar-sensitive comparison behavior and detecting graph/model disagreement when a supporting model is supplied; compare semantic metadata rather than native versus display strings directly.
- [ ] Verify every bare QID resolves to all matching typed records, the same assertion is not copied, and reverse views deduplicate by source assertion ID. Expose ambiguity rather than drop relations.
- [ ] Implement the minimum adapter for runtime `MISC` compatibility while retaining original ID/type in evidence/output; keep source records unchanged.
- [ ] Ensure ordinary entity/relation tools expose geometry presence/type and compact coordinates only, without raw WKT or polygon coordinate arrays. Keep full GeoJSON available through the map path. Test with a large polygon rather than an arbitrary truncation limit.
- [ ] Run Agent model/date/integration/tool tests, then checkpoint reviewed changes. Exit check: deterministic queries pass without provider calls; deferred composite spatial/date behavior remains explicitly open.

## Task 6: Focused regression and integrity tests only

**Estimate:** 5 / 8 / 15 minutes. **Depends on:** T5.
**Produces:** fixture test results and final code diff; no exported project data.

- [ ] Run only the selected exporter/date/diagnostic/Agent tests with small synthetic inputs. Inspect integration tests before selecting them; skip dataset-backed or provider-backed cases.
- [ ] In fixtures, verify unchanged base assertion IDs and node IDs, reverse deduplication, every ambiguous candidate retained, exact geometry round-trip, date precision/calendar and complete denominators.
- [ ] Test checksum/version metadata generation with temporary fixture files only. Do not compute a new release manifest from project datasets.
- [ ] Exit check: focused tests pass, or failures have exact causes. State explicitly that full-data counts, the reported 1,985 ambiguous relations, 16,466 assertions and dated-event discrepancies were not re-evaluated. Those remain future-run checks, not verified results of this code change.

## Task 7: Interface documentation and code handoff

**Estimate:** 4 / 6 / 12 minutes. **Depends on:** T6.
**Produces:** directly related interface docs and reviewed local code checkpoint.

- [ ] Update S2T and Agent README for date/WKT fields, unchanged QID endpoints, permitted `MISC` compatibility and citation limitation. Keep missing dates, relation-family analysis and combined spatial/event-date decisions open.
- [ ] Document the diagnostics/version fields the next separately authorized pipeline run will produce. State that existing JSON, Parquet, ZIP and published deliveries retain their old interface until that run.
- [ ] Review the diff, run available narrow lint checks, and commit only reviewed task files locally. No dependency installation, data packaging or remote push.
- [ ] Report changed files, exact focused test results and limits. Use `Local checkpoint only` for a successful local commit without push.
- [ ] Record actual task times against this estimate only if measured on the same basis; otherwise mark unknown. Separate approval/environment waits from active work.

## Epoch estimate v3: code only

Evidence: sibling `2026-10-26-graph-interface-v2-epoch.json`, updated using installed Epoch CLI 0.5.2. This supersedes the earlier delivery-producing scope.

- Task input unit: minutes; optimistic / likely / pessimistic totals: 62 / 105 / 184. Inputs are model judgments from the inspected code, not measured historical rates.
- Epoch aggregate PERT and serial critical path: 1.85 hours, about 111 minutes. Calibration sample count is zero.
- Epoch simulation, 10,000 iterations: median 1.94 hours (about 116 minutes); rounded P80 0.26 workdays (about 125 minutes), P95 0.28 workdays (about 134 minutes). Epoch uses 480 minutes per workday. These are model simulation results, not calibrated delivery guarantees.
- Proposed execution budget: 90-150 minutes after approval, excluding approval/environment waits. No runtime for a pipeline rerun is included.
- Actual implementation active time, approval wait and environment wait: not measured; implementation has not started. Planning elapsed time is separate from implementation.
- This is the second scope-planning cycle. No further full planning loop is needed; an unresolved code question gets one bounded evidence check or an exact blocker.

## Checkpoints and approval

Scope correction received and verified clock read at 18:47:33 on 26 October 2026, Asia/Jerusalem (UTC+02:00). Plan-update checkpoint: 18:51 on that date.

Execution remains pending owner approval under the owner's rule for tasks over 20 minutes. If approved to start at 18:55 on 26 October 2026, the completion window is 20:25-21:25 Asia/Jerusalem (UTC+02:00), with the first status at 19:05. Recalculate these absolute times if the start changes. Reporting checkpoints are behavioral commitments, not an enforced timer.

Use one inline implementer for shared code interfaces. Scope approval is for code, focused tests and interface documentation only. Relevance remains report-only until its measure/threshold/missing-score policy is agreed. There is no authorization for a pipeline run or remote push.

## Planning self-review

- [x] Each requested code change has an owner, explicit dependency and focused test exit check.
- [x] Pipeline reruns, project-data evaluation, graph export and packaging are excluded throughout.
- [x] No fixed-data counts are claimed as verified by fixture tests.
- [x] Existing identity, assertion and date semantics remain protected; no arbitrary relevance cutoff.
- [x] Epoch outputs, units, uncertainty and separate actual/wait basis are recorded.
- [ ] Owner execution approval remains pending.
