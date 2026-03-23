# eps_skills Customization

This package installs Claude Code slash command skills into `~/.claude/commands/`.

## Installed skills

- `/eps` — EPS overview — what it is, philosophy, getting started
- `/eps-adr` — read an Architecture Decision Record
- `/eps-toml` — full eps.toml manifest reference
- `/eps-dev` — TDD guidelines for developing EPS services and packages
- `/semver-bump` — bump version, commit, tag, and push to GitHub
- `/note` — save a note to the notes app
- `/todo` — add a todo item to the todo app

## Customizing a skill

Each skill is a plain `.md` file in `skills/`. Edit them freely after installing:

```
~/.claude/commands/semver-bump.md
~/.claude/commands/note.md
~/.claude/commands/todo.md
```

Changes take effect the next time you use the skill in Claude Code (no restart needed).

## Adding your own skills

Drop any `.md` file into `~/.claude/commands/` and it becomes a `/skill-name` slash command in Claude Code.
