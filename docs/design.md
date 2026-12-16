# Terminal Viewer Contract

This document specifies a proposed terminal viewer. It makes no claim that the application is implemented.

## Ownership

The core compiles component definitions, executes Programs, persists the SQLite ledger, manages artifacts and evaluates evidence. The viewer requests those records through the public interfaces and presents the returned identities and values.

Root and method selection are explicit user decisions. The viewer can show discovery candidates and contract issues. A preview validates the selected process without executing its scientific code.

## Navigation

Keep project, component revision, run ID and selected event visible. Opening a new run preserves a direct link to its base. Opening a reused value follows the original run and event. A SHA-256 reference remains available in full when a short display label is used.

Show nested calls and bounded control flow from the actual process and execution events. A `parallel` definition describes independent named branches. Display concurrency only where the recorded execution supports it.

## Questions

For every pending question, display its ID, purpose, typed answer contract, context and requested basis. Keep choice, fact, assumption and evidence answers distinguishable. An answer submitted for one run must remain associated with that run and question.

Resume preserves the pinned process and inputs. Changes to either produce a revision. A limit or interrupted action needs the core's recovery result before further work is presented as complete.

## Results

Display operational status independently of claim verdict and acceptance. A completed run can contain failed, conditional, unknown or conflicting claims. Show the claim's relation, scope, selected arguments, checks, premises, conditions and actual supporting events together.

Independence declarations need their scope and provenance visible. Duplicate evidence is one source repeated. Opposing evidence remains visible together. Simulation provenance and physical material state require separate presentation.

## Inspection and Selection

`inspect` exposes runs, events, artifacts, questions and judgments. Use JSON Pointer selection and paging for large arrays. `current=true` requests evidence reassessment with `then`, `now`, `changes`, `integrity` and `reexecuted=false`. It preserves the original findings and appends a `judgment_rechecked` event. Display both the recorded and current judgments with their limits.

Use `operate` with `inspect_lead` to read a chosen workspace source and `select_lead` to record its `reference`, `method` or `evidence` purpose and reason. Show `active_evidence=false` on transferred selections and retain all source and condition fields. Applicable assessment is required before those materials support a receiving claim.

`operate(operation="recheck")` accepts a run, optional explicit `{run, support}` citations in `additional`, and optional `withdrawn` identities. Present its reassessment scope and retain conflicting and unresolved support. A typed method-slot answer is submitted through `advance(action="resume")`. Display the actual `method_selected` event and extended Program identity after successful preflight.

Definitions, libraries and bundles use `noema.component/1`, `noema.library/1` and `noema.bundle/1`. Delivery and bundle operations retain the core's dependency and license records.
