---
id: DR--20261127--process--claude-md-contradiction-resolutions
status: proposed
dateCreated: 2026-11-27
domain: process
changelog:
  - date: 2026-11-27
    version: 0.1.0
    note: Initial draft. Two edits to claude/CLAUDE.md made on branch docs/claude-md-contradictions, owner approved the plan in chat
---

# Resolve two contradictions in the global standing orders and leave five findings unchanged

Labels used below: VERIFIED (checked against the file in this session), INFERRED (a reviewer's judgement, not checked).

## Context

`claude/CLAUDE.md` in this repository is the source of `~/.claude/CLAUDE.md`, the global standing orders every Claude Code session loads. On 2026-11-27 three read-only reviewer subagents each read the whole file through one lens: conflicting rules, rules that cannot be followed literally, and a devil's advocate on the nWave sections. They produced seven distinct findings.

- VERIFIED: six quoted fragments the reviewers cited exist verbatim in the file ("stop and ask", "Routine calls inside the agent", "Don't delegate what you can finish", "This overrides the Delegation Budget", "a finding, not a winner", "Never cite a bare id").
- VERIFIED: one reviewer claim did not reproduce. It said about 7 of 9 Practice bullets are version bookkeeping. A rough count found 6 bullets under the version note.
- INFERRED: the reviewers' judgements of which tensions matter.

**Opportunity Statement.** The orders should let a session tell, without judgement, when it must stop and ask, and what it does when it cannot ask at all. Both gaps cost a session a wrong guess: a hidden decision on one side, an unanswerable "ask" on the other.

## Options Considered

### Option 1: Leave the file unchanged

- No edit cost and no risk of new wording conflicts.
- Keeps the boundary between "the human's domain" and "routine calls" undefined, and leaves a subagent (which has no `Agent` tool and cannot ask) with two rules it cannot satisfy.

### Option 2: Two small edits, and leave the other findings as they are

- Each edit closes a finding the file does not already answer.
- The other findings are either already answered in the file or are design choices, so changing them would add words without removing a conflict.

### Option 3: Wider rewrite

- Would also move the nWave version bookkeeping out of Practice, add a tie-break to the truth hierarchy, and merge the brevity and full-sentence rules.
- Larger Cognitive Load Tax on every session that loads the file. The truth hierarchy already says to surface a conflict and never pick a side, so a tie-break would reverse a deliberate choice.

## Decision

**Option 2**, approved by the owner in chat on 2026-11-27.

Edits made in `claude/CLAUDE.md`:

1. Human/Agent Division of Labour: "stop and ask" now applies to a decision on the **Human decides** list. Any other call is the agent's: proceed, state the choice in one line, and ask only when different readings of the request lead to materially different work.
2. Impossibility Disclosure: a session that lacks a tool a rule requires, such as a subagent with no `Agent` tool or any session that cannot ask the user, says so and hands back. This covers "stop and ask" and nWave dispatch alike.

Disposition of every finding:

| Finding                                | Disposition | Reason                                                                           |
| -------------------------------------- | ----------- | -------------------------------------------------------------------------------- |
| Ask vs. proceed has no boundary        | Edited (1)  | The Human decides list is now the test                                           |
| Subagent cannot dispatch or ask        | Edited (2)  | Impossibility Disclosure already says to stop; the edit names this case          |
| Mandatory agents vs. delegation budget | Unchanged   | The file says the first overrides, and an owner can grant a named-wave exclusion |
| Truth hierarchy has no tie-break       | Unchanged   | By design: surface the conflict, never pick silently                             |
| Brief vs. full sentences               | Unchanged   | The audience-context test already separates chat from durable docs               |
| Rationale vs. brevity                  | Unchanged   | A style tension, not a contradiction                                             |
| Version bookkeeping in Practice        | Deferred    | Moving it to a reference file is a Lean Pivot for the owner to schedule          |

## Exceptions

- Revisit edit (1) if the Human decides list proves too short or too long to apply, for example if sessions keep asking about calls the owner considers routine.
- Revisit the deferred bookkeeping move at the next nWave release that forces an edit to Practice.
- Revisit "Mandatory agents vs. delegation budget" if the cost of small waves is measured and found to outweigh the independence it buys. The file does not measure it today.
