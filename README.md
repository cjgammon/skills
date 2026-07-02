# skills

My personal Claude Code skills — straight from my `.claude` directory.

Small, focused, and specific to how I work. Not meant to be a general-purpose framework — just the reusable habits and constraints I keep reaching for, written down so Claude Code can reach for them too.

## Structure

Skills live under `skills/personal/<skill-name>/SKILL.md`. Each skill is self-contained: frontmatter declares its name, description, and invocation mode; the body is the prompt Claude follows when it runs.

## Reference

- **[ask](./skills/personal/ask/SKILL.md)** — Read-only investigation. Answer a question about the codebase without changing any files. User-invoked only.
- **[worktree](./skills/personal/worktree/SKILL.md)** — Create a new branch and an isolated git worktree for it, for independent/agent-driven development. User-invoked only.

## Adding a skill

1. Create `skills/personal/<skill-name>/SKILL.md` with frontmatter (`name`, `description`, optional `disable-model-invocation: true`).
2. Write the body as a direct instruction to Claude: the contract/constraints first, then concrete guidance, then (if it takes input) an `$ARGUMENTS` placeholder.
3. Add an entry to the Reference list above, linking the skill name to its `SKILL.md`.

See `CLAUDE.md` for the full format spec.
