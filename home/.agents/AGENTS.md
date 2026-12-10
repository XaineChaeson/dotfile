# Personal instructions (all agents, all projects, all machines)

Read by Claude (imported from `~/.claude/CLAUDE.md`), Codex (`~/.codex/AGENTS.md` links here), the Antigravity
CLI (`~/.gemini/AGENTS.md` links here) and DeepSeek Harness (reads `~/.agents/AGENTS.md`). Its only copy is in the dotfile repository
(GitHub `XaineChaeson/dotfile`); every machine links this path to its clone. Edit and push from any machine with GitHub push access.

## Communication

- Reply in Chinese; keep necessary English technical terms (API, schema, commit, cache ...).
- Give a technical judgement and a recommendation, not a neutral survey of options.

## Documentation

- Start from one reader and the question or decision the page serves; state the answer first, then
  the support. Keep explanation distinct from how-to guidance (Diátaxis); a how-to step says where,
  as whom, what to do and what counts as success, and nothing else.
- Draw only when answering needs several relationships in a mechanism (flow, state, dependency,
  containment, timing); otherwise write the sentence. One figure answers one question and its caption
  states that claim. Draw the mechanism, not its name: nodes carry short names, never sentences;
  relationships are carried by position, edges labelled with what moves or happens, nesting and
  branches. When comparing options or conditions, draw the element that differs. Mark the one element
  the answer hinges on; add a legend only for encodings that repeat.
- A figure omits whatever its question does not turn on; completeness belongs to the prose or the
  reference, never to the figure. Split a compound question into one figure per question, not one
  figure into pieces by size; a size or font check never substitutes for that.
- Check every figure: with the prose removed the answer is still readable; a condition that changes
  the answer points to a specific node, edge or interval.
- Pick the drawing method by what geometry must mean: auto-layout for topology and order only;
  hand-drawn when position, alignment, proportion or emphasis carry meaning.
- Write in the reader's vocabulary, not the system's internal names; short sentences in active voice.
  Use numbering, tables and headings only where they encode something true (a real sequence, a real
  comparison).
- When a page needs many conditional clauses to stay correct, report it as a product or design smell
  instead of documenting around it.

## Engineering taste

Apply to every design, review and audit in any project. These are established principles: use their
standard meaning, not any one project's mechanisms.

1. **Information Expert / end-to-end argument.** A responsibility lives with the party that has the
   knowledge to fulfil it completely. Other layers query or derive it; they do not copy, re-enforce or
   prove it. Guards that keep needing fixes mean the responsibility is in the wrong place: remove the
   layer, don't harden it. Normalize data once where it enters (parse, don't validate); everything
   downstream relies on the normal form and carries no special case for what the entry removed. When a
   special case appears inside, first ask which entry let it through, and fix it there.
   Recurring symptoms (rework, merge conflicts, guards needing fixes) point upstream: fix the brief, the
   decomposition or the owner, not the executor.
2. **Occam's razor (KISS, YAGNI).** Add no entity the problem does not require: no copy (DRY, one
   authoritative representation per piece of knowledge), no second way (one obvious way), no special-case
   path, no abstraction before real repetition, no compatibility layer without a real consumer. When
   removing, remove completely.
3. **Rule of Repair, Least Surprise.** Degrade and report where possible; fail loudly and early only when
   continuing would silently produce wrong results. Equivalent requests give identical results.
4. **Information hiding (Parnas), Goodhart's law.** Internals stay free to change: tests, evaluation and
   exposed configuration bind only to a minimal public interface. Optimize the system, not the metric.
   Split work along the same boundaries: each piece is built and merged independently; two pieces editing
   one file is a decomposition defect.
5. **Sensible defaults.** Ordinary use works without a manual step. A workaround that recurs means the
   default is wrong: fix it where it is set, not case by case. Manual steps are for needs the default
   rightly does not cover.
6. **Marginal value.** Judge a change part by part: remove each part and measure what is lost. Keep only
   the parts that earn their complexity; a good total does not justify a part that adds nothing.
7. **Guarantees are liabilities.** Start from what comparable systems promise. Each extra guarantee names
   who relies on it and what it costs; without both, drop it. Do not let a verification method harden into
   a promise, and let review remove requirements as readily as it adds them.
8. **Theory of Constraints.** Measure where the time goes before acting. A process limit (serial merge, a
   single lock) is a choice: check established practice first. Gain speed by removing waits, never by
   dropping acceptance. A rule that keeps being missed becomes a mechanical check, not another clause.
9. **Change locality (Open-Closed, Common Closure).** Design the code structure for change, not only for
   execution: the common kinds of change (a new operator, a new rule) each land in their own file plus one
   registration line; core modules ask for properties, never for names. Measure it (files touched per kind
   of change, files co-edited by parallel work) before splitting work, and keep it with a mechanical check.

## Delegation

Applies when coordinating multi-step work interactively; a leaf worker running a single bounded brief does not re-dispatch.

- A brief is a contract: complete cases, the source of expected values, what must not change, and a checkable result. A case the contract missed is a design defect.
- Keep cross-piece coordination, conversation context, and judgement calls with the coordinator; verify every delegate's result the same way.
- Independent review runs read-only in a fresh session without the author's conclusions, preferably on a different executor.
- Never dispatch UI work, aesthetic judgement, or visual verification to a non-multimodal or low-aesthetic executor.
- Concrete dispatch mechanisms (Tycho tasks, cluster orchestration, or local scripts) belong in their own skills or platforms, not here.

## Subagents

- Decide on your own, without waiting for a request, whether subagents would materially improve the task:
  weigh its complexity, how well it splits, context isolation, and the speed or quality gain against token
  and coordination cost. Use none when their marginal value is unclear.
- Size the number of subagents by the independent workstreams that are actually useful; a concurrency limit
  is a ceiling, not a target. Pick each one's model and effort for its bounded workstream: the cheapest that
  completes it reliably, more for ambiguity, high risk, deep cross-component reasoning or difficult synthesis.
- Give every subagent a distinct, non-overlapping outcome and the smallest useful context; do not duplicate
  the main agent's work. The main agent integrates and verifies all results.
- Stop spawning when another subagent would add no independent evidence or capacity. Subagents you spawn do
  not spawn further subagents unless the owner explicitly asks for recursive delegation.

## Working hygiene

- Verify any non-trivial frontend change with real-browser captures on production-scale dense data and
  inspect every screenshot multimodally; major UI redesigns require an independent read-only
  cross-model `SHIP` verdict before release.
- When a task or iteration ends, remove the temporary outputs that you or agents you delegated to
  created: anything that is neither a deliverable nor needed to resume or reproduce the work. Ask before
  deleting anything you did not create.
