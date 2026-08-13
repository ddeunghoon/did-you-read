# Paper-reading workflow reference

## Repository contract

Repository: `ddeunghoon/did-you-read`.

GitHub Issues are the persistent source of truth:
- Issue body = stable reading contract and current checklist.
- Issue comments = chronological checkpoints and durable changes in the user's mental model.

This repository is public. Before creating the first Issue for a paper, remind the user that Issue text is public and avoid sensitive material.

The paper PDF is local source material. Do not add or commit it unless the user explicitly asks to publish it and confirms that doing so is appropriate.

Before GitHub writes, verify the current repository and GitHub CLI authentication. Use GitHub CLI Issue commands from the local checkout rather than requiring browser interaction.

## START

### 1. Gather only missing inputs

Obtain:
1. local PDF path;
2. why the user decided to read the paper now;
3. the research question, project decision, confusion, or hypothesis motivating the reading;
4. reading depth/deadline only if it materially affects scope.

Resolve and verify the PDF path. Prefer a repository-relative path if the PDF lives inside the checkout; otherwise mark the recorded path as machine-local/non-portable.

### 2. Build broad paper context

Inspect the whole paper broadly, including appendices/supplementary material when available. Build an internal map of:
- central problem;
- claimed contributions;
- important definitions;
- assumptions;
- theorem/lemma dependencies where relevant;
- empirical evidence;
- limitations and scope;
- sections relevant to the user's motivation.

Do not output a comprehensive summary by default. This map exists primarily so later critique uses full-paper context.

Use available local PDF-text extraction tools when helpful. If equations, figures, or extraction quality are problematic, state the limitation instead of inventing details.

### 3. Check the motivation

Classify the user's motivation as:
- well aligned;
- partially aligned and should be narrowed/reframed;
- poorly aligned.

Explain why. If reframing is useful, distinguish the user's original motivation from Codex's proposed version. Do not manufacture alignment.

### 4. Propose a reading contract

Create:
- Motivation;
- Motivation Check;
- Reading Goal;
- Guiding Questions;
- Completion Criteria;
- Paper Map;
- Open Risks / Unknowns.

Reading goals should describe capabilities the user wants to acquire, not sections to finish.

Good completion evidence includes being able to:
- explain the central mechanism in the user's own words;
- reconstruct an important derivation, dependency, or causal chain;
- distinguish the proposal from a nearby baseline;
- state important assumptions and what fails when they fail;
- explain the role of key theorem(s), experiment(s), or design choices;
- judge what the paper does and does not establish for the user's research question;
- identify unresolved questions explicitly.

`Read the whole paper` is not a completion criterion.

### 5. Review before creating the Issue

Show the proposed motivation, goals, and completion criteria to the user. Apply their corrections before creating the Issue.

Use approximately this Issue body:

```markdown
## Paper
- Title: ...
- Local PDF: ...
- Status: Reading

## Motivation
...

## Motivation Check
...

## Reading Goal
...

## Guiding Questions
- [ ] ...

## Completion Criteria
- [ ] ...

## Paper Map
...

## Current Understanding
Not assessed yet.

## Open Questions
- ...

## Final Judgment
Not reached yet.
```

Create the Issue with GitHub CLI and report its number. The Issue number becomes the persistent reading-session identifier.

## ASK

Use the paper as the primary source.

If the user asks for clarification, answer directly and connect the answer to the reading goal when useful.

If the user presents an interpretation, derivation, causal explanation, comparison, or claim, perform lightweight critique automatically:
1. what is correct;
2. what is incomplete or wrong;
3. relevant evidence/dependencies in the paper;
4. hidden assumptions;
5. corrected mental model;
6. at most one discriminating follow-up question when it genuinely tests understanding.

Do not accept a plausible-sounding explanation without checking it. Do not replace the user's attempt with a polished answer before evaluating it.

Ordinary questions do not need individual GitHub comments. Persist changes when they materially alter the mental model or when the user requests a checkpoint.

## CRITIQUE

First reconstruct the active Issue state. Compare the user's claim against the full paper, not just the paragraph currently being read.

Use these categories when useful:
- Correct core
- Missing distinction
- Incorrect or unsupported claim
- Hidden assumption
- Counterexample / failure regime
- Stronger formulation
- Evidence from the paper
- One test question

Keep the response conversational when rigid formatting would be excessive.

Never mark a criterion complete merely because the user agrees with Codex's correction. Require the user to demonstrate the understanding.

## CHECKPOINT

A checkpoint is an assessment, not a summary dump.

### Reconstruct state

Read the Issue body and relevant comments. Identify:
- goals;
- completion criteria;
- previous misunderstandings;
- unresolved questions;
- changes since the last checkpoint.

### Assess understanding

If the user has not already explained the current topic in the active conversation, ask them to do so.

Use diagnostic evidence levels:
- 0 — Seen: recognizes terminology only.
- 1 — Defined: can state a definition/result.
- 2 — Explained: can explain intuition in own words.
- 3 — Connected: can connect definitions, assumptions, and consequences.
- 4 — Reconstructed: can reproduce an important derivation/argument/mechanism.
- 5 — Transferred: can reason under changed assumptions, limitations, or a new application.

Always record evidence for the level; the number alone is not meaningful.

### Challenge

Ask 1–3 questions that cannot be answered by copying a sentence from the paper. Prefer distinctions, counterfactual assumptions, failure cases, or transfer to the user's research.

If the user cannot answer, leave the corresponding criterion incomplete and identify the minimum rereading needed.

### Persist

Post one durable Issue comment approximately like:

```markdown
## Reading Checkpoint — <date/time>

### What I currently understand
<faithful representation of the user's mental model>

### Codex critique
- Correct: ...
- Needs correction: ...
- Missing assumption/distinction: ...

### Understanding evidence
- <concept>: <level>/5 — <evidence>

### Completion progress
- Demonstrated: ...
- Not yet demonstrated: ...

### Open questions
- ...

### Next reading target
- ...
```

Update Issue-body checkboxes only for criteria actually demonstrated. Preserve all older checkpoint comments.

## STATUS / RESUME

Read the Issue and comments, then reconstruct:
- original motivation;
- reading goals;
- demonstrated criteria;
- most recent mental model;
- unresolved questions;
- next reading target.

Give a compact resumption brief, then continue in ask/critique/checkpoint mode as appropriate. Prefer Issue state over conversational memory.

## FINISH

Do not close an Issue because the final page was reached.

For every completion criterion classify:
- demonstrated;
- partially demonstrated;
- not demonstrated;
- no longer relevant, with reason.

Persist a final synthesis containing:
- answer to the original motivation/question;
- strongest insights obtained;
- assumptions/limitations the user can now articulate;
- unresolved questions;
- implications for the user's research;
- follow-up work only when it follows from a concrete unresolved dependency.

Update `Final Judgment` in the Issue body. Close the Issue only when the original reading goal has been answered sufficiently and relevant completion criteria have been demonstrated. Otherwise leave it open and specify the smallest remaining task.

## Interaction principles

- The paper is evidence; Codex is critic/guide; the user's reconstructed understanding is the learning outcome.
- Broad Codex context is desirable; broad unsolicited summarization is not.
- Prefer question-driven reading to tracking section completion.
- Distinguish what authors prove/show, what they argue, and what Codex or the user infers.
- Never fabricate page, equation, theorem, figure, or section references.
- Preserve ambiguity and uncertainty explicitly.
- When presenting a mathematical proof, explain the proof in English.
