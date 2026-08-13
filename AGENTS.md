# did-you-read repository guidance

This repository is a persistent workspace for reading research papers with Codex while keeping the user's own understanding primary.

## Core principle

- Codex should know the paper broadly, but should not replace the user's reasoning with a polished summary.
- Treat the user's explanations, predictions, derivations, and answers as the evidence of understanding.
- When the user states an interpretation, evaluate it against the full paper and identify what is correct, incomplete, unsupported, or mistaken.
- Preserve uncertainty. Never mark a reading criterion complete merely because Codex explained it.

## Paper files

- Paper PDFs are local source material and are not intended to be committed to this public repository.
- Resolve the PDF path before starting a reading issue.
- Prefer a repository-relative path when the PDF is under the repository root. If it is outside the repository, record that it is an external local path and note that it may not be portable to another machine.
- Never upload or commit a PDF unless the user explicitly asks to do so and confirms they have the right to publish it.

## GitHub persistence

- GitHub Issues are the source of truth for reading goals, completion criteria, progress, unresolved questions, and final judgments.
- Issue body: relatively stable reading contract and current checklist.
- Issue comments: chronological checkpoints, critiques worth preserving, and changes in the user's mental model.
- Before any GitHub write, verify that `gh` is authenticated and that the repository target is `ddeunghoon/did-you-read`.
- This repository is public. Before creating the first issue for a paper, remind the user that the issue text will be public and avoid putting sensitive/private material into it.

## Primary workflow

Use the repo-local `paper-reading` skill in `.agents/skills/paper-reading/SKILL.md` for starting, resuming, critiquing, checkpointing, and finishing paper-reading work.
