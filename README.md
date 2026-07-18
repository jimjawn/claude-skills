# claude-skills

Public Claude Code skills — open source picks and community finds.

Each skill lives in its own directory with a `SKILL.md` as the entry point. Built `.skill` bundles live in `out/`.

## Skills

| Skill | Description |
|-------|-------------|
| [grill-me](./grill-me/SKILL.md) | Relentlessly interviews you about a plan or design, checkpointing every answer to a brainstorm file |

## Installing a skill

Copy the skill directory into `~/.claude/skills/`:

```bash
cp -r grill-me ~/.claude/skills/
```

Or install the `.skill` bundle directly in Claude Code via the marketplace UI.

## Building a .skill bundle

A `.skill` file is a ZIP archive with the skill directory as the root. Run from the repo root:

```bash
# grill-me
zip -r out/grill-me.skill grill-me/
```

To rebuild all skills at once:

```bash
for d in */; do [ -f "$d/SKILL.md" ] && zip -r "out/${d%/}.skill" "$d"; done
```

## Adding a new skill

1. Create a directory: `mkdir my-skill`
2. Add a `SKILL.md` (the entry point Claude loads)
3. Add supporting files in subdirectories as needed
4. Build the bundle: `zip -r out/my-skill.skill my-skill/`
5. Commit and push
6. Add a row to the Skills table above
