# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository purpose

This is a personal collection of Claude Code skills (`cjgammon/skills`). It has no build, lint, or test tooling — it's a content repository of Markdown skill definitions consumed by Claude Code, not a software project with source code to compile or run.

## Structure

- `skills/personal/<skill-name>/SKILL.md` — skill definitions, namespaced under `personal/`. Each skill lives in its own directory containing a `SKILL.md`.
- `.agents/`, `.claude-plugin/`, `docs/`, `scripts/` — currently empty scaffolding directories reserved for future agent definitions, plugin manifest, documentation, and helper scripts respectively.

## Skill file format

Each `SKILL.md` starts with YAML frontmatter followed by Markdown instructions:

```yaml
---
name: skill-name
description: One-line description of when/why to invoke this skill.
disable-model-invocation: true   # optional — set when the skill should only be triggered explicitly (e.g. via slash command), not auto-invoked by the model
---
```

The body is the prompt/instructions given to Claude when the skill runs. See `skills/personal/ask/SKILL.md` for a complete example: it defines a read-only investigation mode, explicitly enumerating which tools are safe to use (read-only) versus forbidden (anything that mutates files or state), and ends with a `$ARGUMENTS` placeholder for the invocation's input.

When authoring a new skill, follow this same shape: clear frontmatter, an explicit statement of the skill's contract/constraints, concrete guidance on how to behave, and (if the skill takes input) an `$ARGUMENTS` placeholder at the end.

## Keeping the README in sync

Every skill under `skills/personal/` must have an entry in the top-level `README.md`'s Reference list, linking the skill name to its `SKILL.md`, with a one-line description of what it does and its invocation mode (user-invoked vs. model-invoked). When you add, rename, or remove a skill, update that list in the same change.
