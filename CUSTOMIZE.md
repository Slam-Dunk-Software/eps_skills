# eps_skills Customization

This package installs Claude Code slash command skills into `~/.claude/commands/`.

## Installed skills

- `/semver-bump` — bump version, commit, tag, and push to GitHub
- `/epc-release` — build a Cargo release binary and restart via EPC
- `/note` — save a note to the notes app
- `/todo` — add a todo item to the todo app

## Customizing a skill

Each skill is a plain `.md` file in `skills/`. Edit them freely after installing:

```
~/.claude/commands/semver-bump.md
~/.claude/commands/epc-release.md
~/.claude/commands/note.md
~/.claude/commands/todo.md
```

Changes take effect the next time you use the skill in Claude Code (no restart needed).

## Adding your own skills

Drop any `.md` file into `~/.claude/commands/` and it becomes a `/skill-name` slash command in Claude Code.
