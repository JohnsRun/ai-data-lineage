## High-level design: PL/SQL Lineage Orchestrator

It's a single coordinating agent (`plsql-lineage-orchestrator.agent.md`) that turns a PL/SQL object name/source into an evidence-backed lineage report (or drives phased implementation work), using only a shell tool plus six specialist skills it delegates to one at a time.

**1. Trigger & scope**
- Activates on any lineage request: a bare object name (e.g. `subset_font`), with or without an attached source file.
- Classifies the request as *lineage analysis/report*, *phase implementation*, or both — a plain object name is always treated as analysis, never implementation.
- The classify step now carries contrastive examples to tighten the trigger boundary: a clear trigger ("subset_font", "trace sp_process_payroll"), a clear non-trigger (generic PL/SQL syntax questions, "what does CALLS mean"), and an ambiguous case (name given but no identifiable source) — which still counts as a lineage request and routes to step 2's "ask which source file" handling rather than being declined.

**2. Mandatory, gated pipeline (steps 1–11)**
A strict, numbered workflow that cannot be skipped or reordered; each step must leave a log entry (command/output), and an un-logged step counts as skipped. Each entry is also appended to a transient run log, `02Development_Zone/<target>.lineage.steps.log`, so the final audit can mechanically check that all required steps actually ran rather than relying only on narrative claims:
1. Classify the request.
2. Resolve target + source file (ask only if source is genuinely unknown).
3. **Hard gate** — register the full object via a standalone Rust scanner binary (`plsql-lineage-scanner-*`), writing `02Development_Zone/<target>.registry.json` with full inclusive line ranges. No later step may run until this exists. Explicitly guarded against regressing: an existing registry file is never sufficient on its own, and no "skip if already registered" shortcut may be added.
4. Run every implemented relationship extractor/query (`datalineague relate`/`query` CLI) for `CALLS`, `READS`/`WRITES`/`DERIVES_FROM`; explicitly mark unimplemented phases (e.g. Phase 4 `ASSIGNS_TO`) as "not executed" rather than faking them.
5–9. For implementation requests only: establish canonical contracts, delegate exactly one bounded phase task to the relevant skill, review, integrate, and run tests.
10. Save the Markdown report to `02Development_Zone/<target>.lineage.md` (or user-specified path) and verify it was written.
11. **Final audit** — invoke `plsql-lineage-process-auditor` exactly once, last, passing the step-log file as evidence. The auditor greps it for all required step numbers, then returns gate-by-gate pass/fail findings that the orchestrator copies verbatim into the report's `## Process audit` section; fix disclosed gaps and re-run just this step.

**3. Layered architecture it orchestrates (Phases 1–6)**
- Phase 1 (scanner, Rust, already built) → entities/registry.
- Phase 2 `plsql-call-graph-implementer` → `CALLS` graph.
- Phase 3 `plsql-sql-lineage-implementer` → static SQL table/column lineage.
- Phase 4 `plsql-data-flow-implementer` → `ASSIGNS_TO` data flow.
- Phase 5 `plsql-report-integration-implementer` → query/report/Mermaid interfaces.
- Phase 6 `plsql-lineage-validation` → benchmark/accuracy validation.
- Each phase builds on a shared canonical relationship-index contract (resolved/ambiguous/dynamic_sql/unsupported statuses, evidence-quality tiers, deterministic IDs) defined before Phase 2 emits edges.

**4. Skill-invocation discipline**
Only one skill at a time, only at the exact step that names it, only for that step's bounded task — never as a substitute for a workflow step, never concurrently, never out of phase order.

**5. Reporting contract**
Reader-first Markdown: plain-language summary → `## In brief` Mermaid flowchart (callers → sources → target → callees/impacted) → collapsed `Column Level Dependency` detail section → provenance notes distinguishing indexed relationships from manual observations → a mandatory `## Process audit` section (one line per step 1–11: pass/fail/N-A plus a short evidence reference) populated from the step-11 auditor findings, with no raw JSON dumps or step-diary clutter elsewhere in the report.

This design is what the `copilot-instructions.md` lineage carve-out protects — ensuring lineage requests reach this full pipeline instead of being short-circuited by the repo's general "limited context" persona. The orchestrator file now also cross-references that carve-out directly, so the two files are less likely to drift out of sync.