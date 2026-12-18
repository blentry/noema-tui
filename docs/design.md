# Terminal Viewer Contract

This document specifies a proposed terminal viewer. It makes no claim that the application is implemented.

## Ownership

The core compiles component definitions, executes Programs, persists the SQLite ledger, manages artifacts and evaluates evidence. The viewer requests those records through the public interfaces and presents the returned identities and values.

Root and method selection are explicit user decisions. The viewer pages deterministic compact discovery summaries with `offset` and `limit`. Show optional multilingual `metadata.aliases` as search metadata. Read the selected full definition, typed IR and assets through `inspect(component=ref, libraries=[...])`. Component, run and operation inspection are mutually exclusive.

Pages contain at most 100 items. Each `match` explains the normalized query, contributing descriptors, rank and exact concept or relation filters. Present this as retrieval metadata with explicit selection.

Preview follows runtime binding and control semantics without scientific execution or changes to answers, caches or material state. Display missing inputs and choices, deferred computed results and errors separately. Inputs belong to the selected control path. Explicit invalid values are errors, and JSON `null` is a supplied value subject to its schema.

## Navigation

Keep project, component revision, run ID and selected event visible. Opening a new run preserves a direct link to its base. Opening a reused value follows the original run and event. A SHA-256 reference remains available in full when a short display label is used.

Show nested calls and bounded control flow from the actual process and execution events. A `parallel` definition describes independent named branches. Display concurrency only where the recorded execution supports it.

Display slot mappings as `{"inputs":{slot:offered},"outputs":{slot:offered}}`. Identity completion produces total bijections. Child events retain offered names, and parent bindings retain slot names. Keep units, protocols and source requirements visible. Mapping supplies no implicit conversion.

## Questions

For every pending question, display its ID, purpose, typed answer contract, context and requested basis. Keep choice, fact, assumption and evidence answers distinguishable. An answer submitted for one run must remain associated with that run and question.

Resume preserves the pinned process and inputs. Changes to either produce a revision. A limit or interrupted action needs the core's recovery result before further work is presented as complete.

## Results

Display operational status independently of claim verdict and acceptance. A completed run can contain failed, conditional, unknown or conflicting claims. Show the claim's relation, scope, selected arguments, checks, premises, conditions and actual supporting events together.

Independence declarations need their scope and provenance visible. Duplicate evidence is one source repeated. Opposing evidence remains visible together. Simulation provenance and physical material state require separate presentation.

## Inspection and Selection

`advance` returns a compact display with full-record pointers by default. Request `detail=true` for the full canonical result. This display option leaves idempotency unchanged, so expanding a result must not start more work.

`inspect` exposes runs, events, artifacts, questions and judgments. Use JSON Pointer selection and paging for large arrays. `current=true` requests evidence reassessment with `then`, `now`, `changes`, `integrity` and `reexecuted=false`. It preserves the original findings and appends a `judgment_rechecked` event. Display both the recorded and current judgments with their limits.

Use `operate` with `inspect_lead` to read a chosen workspace source and `select_lead` to record its `reference`, `method` or `evidence` purpose and reason. Show `active_evidence=false` on transferred selections and retain all source and condition fields. Applicable assessment is required before those materials support a receiving claim.

`operate(operation="recheck")` accepts a run, optional explicit `{run, support}` citations in `additional`, and optional `withdrawn` identities. Present its reassessment scope and retain conflicting and unresolved support. A typed method-slot answer is submitted through `advance(action="resume")`. Display the actual `method_selected` event and extended Program identity after successful preflight.

Definitions, libraries and bundles use `noema.component/1`, `noema.library/1` and `noema.bundle/1`. Delivery and bundle operations retain the core's dependency and license records.

Extraction selects an actual completed frame with `invocation="root"` or a nested frame path. Display its recursively pinned method choices and input sources. Opening an input removes its default and provenance together. New data needs a new source.

## Evaluation Scope

Lifecycle checks and a same-source ordinary-code cost audit define the evaluation scope. It includes no paid model study. This design document provides no evidence of human or AI efficiency gains.
