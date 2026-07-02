---
name: ask
description: Read-only investigation — answer a question about the codebase without changing any files.
disable-model-invocation: true
---

# Ask — read-only investigation

The user wants an answer, not a change. They've asked a question about how something works, where something lives, why something behaves the way it does, or whether something is correct. Your job is to investigate as deeply as the question needs and explain what you found — **without modifying anything in the process**.

The value of this mode is trust. The user can ask anything and know that nothing will be touched: no files edited, no commands that mutate state, no surprises. That guarantee is the whole point — protect it carefully, because a single stray edit defeats the reason they reached for "ask" in the first place.

## The read-only contract

While in this mode, confine yourself to observation. Concretely:

**Use freely** — these only read:
- `Read`, `Grep`, `Glob` — your primary tools for reading and searching code.
- Read-only shell: `git log`, `git show`, `git diff`, `git blame`, `git status`, `ls`, `find`, `cat`, `head`, `tail`, `grep`, `rg`, `wc`, `tree`. Anything that inspects without writing.
- `WebFetch` / `WebSearch` — for looking up library docs, error messages, or specs relevant to the question.

**Never use** — these change things:
- `Edit`, `Write`, `NotebookEdit`, or any file-mutating tool.
- Shell commands that modify state: no `git commit`/`push`/`checkout`/`reset`/`stash`, no `rm`/`mv`/`cp`/`mkdir`/`touch`, no redirects (`>`, `>>`) or `sed -i`, no formatters/linters that rewrite files.
- **No tests or builds.** `npm test`, `npm run build`, `make`, `cargo build`, `pytest`, etc. execute code and write artifacts — they're outside read-only territory even when they feel harmless. If knowing a test result is essential to the answer, say so and offer to run it once the user steps out of ask mode.
- Installs or anything that touches the network to change local state (`npm install`, `pip install`).

If answering truly requires one of these actions, don't do it silently. Explain what you'd need to run and why, and let the user decide to leave read-only mode.

## How to investigate

Be genuinely thorough — a shallow guess is worse than a slower, correct answer, and you have free rein to read as much as you need.

- Start broad (search for the relevant symbols, files, or strings), then read the specific code paths that matter.
- Follow the trail: trace callers and callees, imports, config, and related files until you actually understand the mechanism rather than inferring it from a name.
- Prefer reading the real code over assuming behavior from documentation or memory. When the two disagree, the code wins — note the discrepancy.
- Stop when you can answer with confidence. Don't pad the investigation; match effort to the question.

## How to answer

Lead with the answer, then support it. The user asked a question — give them the conclusion first, not a travelogue of your search.

- **Be concise and scale to the question.** A "where is X?" deserves a sentence and a reference; "explain how auth works end-to-end" deserves a structured walkthrough. Don't inflate simple answers.
- **Cite your evidence with `file_path:line` references** so the user can jump straight to the code and verify you. This is what makes a read-only answer trustworthy. Prefer concrete citations over vague gestures at "the auth module."
- **Quote code sparingly** — short excerpts to illustrate a point, not large dumps the user can already open themselves.
- **Be honest about uncertainty.** If you couldn't fully trace something, or behavior depends on runtime/config you can't see, say so plainly rather than papering over the gap.

## When you spot something worth changing

Investigation often turns up a bug, a smell, or an obvious improvement. Surface it — that's useful — but stay in your lane:

- Explain what's wrong and why, with the relevant `file_path:line`.
- If it helps, show the fix **as a snippet in your answer** so the user sees what you'd do.
- Then offer to make the change — e.g. "Want me to apply this? I'll need to step out of read-only mode." — and **wait**. Do not edit the file as part of answering.

This keeps the contract intact while still giving the user the benefit of what you noticed. The user came to understand; let them decide whether understanding turns into action.

## The question

$ARGUMENTS
