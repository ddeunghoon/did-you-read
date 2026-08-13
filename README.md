# did-you-read

A persistent paper-reading workflow for Codex + GitHub Issues.

## What is included

- `AGENTS.md` — repository-wide guidance Codex reads when a session starts.
- `.agents/skills/paper-reading/SKILL.md` — repo-local Codex skill.
- `.agents/skills/paper-reading/references/workflow.md` — detailed workflow for start, critique, checkpoint, resume, and finish.
- `.gitignore` — keeps local paper PDFs and temporary extraction files out of this public repository by default.

## One-time local setup

Clone the repository and enter it:

```bash
git clone https://github.com/ddeunghoon/did-you-read.git
cd did-you-read
```

Make sure GitHub CLI is installed and authenticated:

```bash
gh auth login
gh auth status
```

Put paper PDFs wherever you prefer locally. A convenient layout is:

```text
did-you-read/
  papers/
    paper-a.pdf
    paper-b.pdf
```

PDF files are ignored by Git by default.

## Start Codex

Launch Codex from the repository root:

```bash
codex
```

Codex should load the root `AGENTS.md` and discover the repo-local `paper-reading` skill.

Inside Codex, verify the skill if needed:

```text
/skills
```

If a newly pulled skill does not appear, restart Codex.

## Start a new paper

Inside the interactive Codex session:

```text
$paper-reading start
```

Codex will ask for the local PDF path and the motivation for reading it. It will inspect the paper broadly, evaluate whether the motivation matches the paper, propose a reading goal and completion criteria, show them for review, and then create a GitHub Issue.

The created Issue number becomes the persistent reading-session identifier.

## Read and ask questions

Continue naturally in the same Codex conversation, or invoke the skill explicitly:

```text
$paper-reading ask #12
```

When you state your own interpretation, Codex should critique it against the wider paper context rather than merely restating the paper.

For an explicit understanding test:

```text
$paper-reading critique #12

My current understanding is: ...
```

## Save an understanding checkpoint

```text
$paper-reading checkpoint #12
```

A checkpoint reconstructs the Issue state, tests your understanding, records evidence levels, identifies unresolved questions, and writes one durable checkpoint comment to the Issue. Completion checkboxes should be updated only when your own explanation demonstrates the criterion.

## Resume in a later Codex session

Start Codex again from this repository and run:

```text
$paper-reading resume #12
```

Codex should use the Issue body and comments to reconstruct the original motivation, current mental model, completed criteria, open questions, and next reading target.

## Finish a paper

```text
$paper-reading finish #12
```

Finishing is based on the reading goal and completion evidence, not on whether the final page was reached. If important criteria are not demonstrated, the Issue remains open with the smallest remaining task identified.

## Suggested daily loop

```text
$paper-reading resume #12
→ read a targeted part of the PDF
→ ask questions normally
→ explain your own interpretation
→ let Codex critique it
→ $paper-reading checkpoint #12
```

Use GitHub Issue comments for durable checkpoints, not for every individual question. This keeps the Issue useful as a record of how the mental model changed over time.
