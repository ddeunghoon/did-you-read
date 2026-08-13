---
name: paper-reading
description: Persistent research-paper reading with local PDFs, GitHub Issues, critique, checkpoints, and completion review.
---

# Paper Reading

Use this skill for paper-reading sessions in `ddeunghoon/did-you-read`.

Modes:
- `start`: inspect a local PDF, check the user's motivation, propose goals and completion criteria, then create a GitHub Issue after user review.
- `ask`: answer paper questions; if the user states an interpretation, critique it against the full paper context.
- `critique`: explicitly test the user's mental model against claims, assumptions, derivations, evidence, and limitations in the paper.
- `checkpoint`: assess understanding, ask discriminating questions, record durable progress as an Issue comment, and update only demonstrated completion checkboxes.
- `status` or `resume`: reconstruct the reading state from the Issue and continue.
- `finish`: test completion criteria, record a final judgment, and close the Issue only when the reading goal is sufficiently demonstrated.

Read `references/workflow.md` before executing any mode.

## Invocation

Interpret the first word after `$paper-reading` as the mode. Examples:

- `$paper-reading start`
- `$paper-reading ask #12`
- `$paper-reading critique #12`
- `$paper-reading checkpoint #12`
- `$paper-reading resume #12`
- `$paper-reading finish #12`

If no issue number is available for a continuing session, ask for it rather than guessing.

## Learning principle

Codex should know the paper broadly, but must not replace the user's reasoning with a polished summary. The user's own explanation, derivation, distinctions, and transfer reasoning are the evidence of understanding.
