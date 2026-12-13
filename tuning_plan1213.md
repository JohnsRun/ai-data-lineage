# Tuning Plan — PL/SQL Lineage Orchestrator (2026-12-13)

> Note: online search engines and doc sites were unreachable from this sandbox (DNS to
> search/docs domains was blocked), so this plan is grounded in established agent-prompting
> practices (explicit step gating, contract-first design, self-verification, few-shot
> anchoring, instruction-conflict elimination) applied directly to the existing files in this
> repo, rather than external citations.

## Scope
Tune the existing solution:
- [.github/agents/plsql-lineage-orchestrator.agent.md](.github/agents/plsql-lineage-orchestrator.agent.md)
- [.github/copilot-instructions.md](.github/copilot-instructions.md)
- Supporting skills under [.github/skills/](.github/skills)

No new architecture — this is about making the existing 11-step pipeline more reliably
triggered, followed, and verified.

## Findings → Tuning opportunities

1. **Instruction conflicts still possible elsewhere.** The lineage carve-out was added to
   `copilot-instructions.md`, but nothing stops a *future* edit to that file (or a new
   instruction file) from reintroducing a conflicting "stay minimal" rule without the carve-out.
   → Add a one-line cross-reference in the orchestrator agent file itself, pointing back at the
   carve-out, so the dependency is visible from both sides.

2. **Step-skipping is only prevented by narrative instruction, not a checkable artifact.**
   The "log entry per step" rule is good, but there's no required machine-checkable marker
   (e.g. a per-run step-log file) the auditor can diff against the 11 required steps.
   → Have the agent append each step's status to a transient run log
   (`02Development_Zone/<target>.lineage.steps.log` or similar) that the
   `plsql-lineage-process-auditor` skill can grep for all 11 step numbers before approving.

3. **Few-shot anchoring is thin.** Only one reference report
   ([sp_get_hours.lineage.md](.github/agents/plsql-lineage-orchestrator/sp_get_hours.lineage.md))
   exists, and it's explicitly "style only, not evidence." A single example is weaker than
   2–3 showing different edge cases (e.g. one with an `UNTERMINATED_ROUTINE` diagnostic, one with
   an `ambiguous`/`dynamic_sql` edge, one implementation-request example).
   → Add 1–2 more short reference examples covering a partially-resolved case and an
   implementation-request output, so the model has more pattern diversity to imitate.

4. **Classify step (step 1) has no negative examples.** It states a bare object name is
   always lineage analysis, but doesn't show what request phrasing should NOT trigger the
   full workflow (e.g. "explain what CALLS means" or a generic syntax question). Without a
   negative boundary, the model may over-trigger on unrelated SQL questions, or by the same
   ambiguity, under-trigger when phrasing is slightly different from the canonical example.
   → Add 2–3 contrastive examples: one clear trigger, one clear non-trigger, one ambiguous case
   with the resolution ("ask which object" only when source is truly unidentifiable).

5. **Gate 3 (registration) has no idempotency/freshness statement.** It says "there is no
   'already registered' shortcut," which is correct for correctness but means every request
   re-scans even unchanged files — fine for correctness, costly for iteration. Not a bug, but
   worth an explicit "always re-run, this is intentional, do not optimize it away" comment so
   future edits don't silently add a skip-if-exists shortcut that reintroduces the original bug.

6. **Final audit (step 11) has no explicit failure-handling contract back to the user.**
   The instructions say "resolve audit failures... otherwise disclose them," but don't define
   what "disclose" must contain (e.g. a required `## Process audit` subsection in the report
   with pass/fail per gate). Without a fixed output location, disclosure quality varies run
   to run.
   → Require a standard `## Process audit` section in every report: gate-by-gate pass/fail with
   one-line evidence each, emitted by the auditor skill's findings.

7. **Mermaid/report style rules are long prose; could be a compact checklist.** Long
   descriptive rules (naming conventions, node suffix rules, etc.) are more reliably followed by
   LLMs as a numbered checklist than as paragraphs. Low-risk, moderate-benefit tuning.

8. **No explicit model-agnostic instruction to prefer the smallest sufficient context before
   escalating to full source reads**, i.e., no guidance to reuse already-produced registry/
   relation JSON instead of re-reading full source files repeatedly within the same run —
   this can reduce token usage without changing correctness.

## Proposed changes (in priority order)

| # | Change | File | Risk |
|---|--------|------|------|
| 1 | Add explicit step-log artifact requirement + auditor grep check | agent.md, process-auditor skill | low |
| 2 | Add 2–3 contrastive classify examples (trigger / non-trigger / ambiguous) | agent.md step 1 | low |
| 3 | Add cross-reference comment linking to copilot-instructions.md carve-out | agent.md header | low |
| 4 | Add required `## Process audit` report subsection contract | agent.md step 11 + Output section | medium (changes report shape) |
| 5 | Add 1–2 more reference examples (partial resolution, implementation request) | new files under .github/agents/plsql-lineage-orchestrator/ | low |
| 6 | Add explicit "always re-run step 3, do not add a skip-if-exists shortcut" guard comment | agent.md step 3 | low |
| 7 | Convert long prose style rules to numbered checklists | agent.md reporting section | low (cosmetic) |
| 8 | Add context-reuse guidance (reuse registry/relations JSON before re-reading source) | agent.md Execution rules | low |

## Suggested rollout

1. Implement items 1–3 and 6 first (cheapest, directly reinforce the recent bug fix).
2. Implement item 4 (process-audit report contract) and validate against one existing target
   (`sp_get_hours` or `subset_font`) to confirm report shape stays reader-friendly.
2a. Update `plsql-lineage-process-auditor` skill accordingly so it emits the audit section.
3. Add reference examples (item 5) once the audit section format is finalized, so they stay in sync.
4. Apply item 7 (checklist conversion) and item 8 (context-reuse) as a low-risk cleanup pass.

## Validation after tuning
- Re-run a lineage request for an already-registered object (e.g. `sp_get_hours`) and confirm:
  - All 11 steps logged, including the new step-log artifact.
  - Report contains the new `## Process audit` section with per-gate pass/fail.
  - No regression in Mermaid diagram validity or report readability.
- Run a deliberately ambiguous/non-lineage SQL question and confirm the orchestrator is
  correctly NOT triggered (classify step's negative example holds).
- Run `uv run python -m unittest discover -s tests -v` to confirm no regressions if any
  Python-side skill files were touched.

## Out of scope
- No new phases, extractors, or schema changes.
- No change to the scanner binaries or `datalineague` CLI behavior.
