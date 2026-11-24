# lemony-skills

Agent skills. Each folder holds a `SKILL.md` plus any references it points to.

| Skill | What it does |
| --- | --- |
| [`humaine`](humaine/SKILL.md) | Makes a UI feel human instead of machine-made: strict UI rules, 20 slop tells to remove, 20 UX laws to implement, craft tips and a final audit. |

## Install

### opencode

Point `skills` at this folder in `opencode.json`:

```json
{
  "skills": ["./lemony-skills"]
}
```

Discovery scans nested folders for `SKILL.md`, so both `/humaine` and `@humaine` work.

### Claude Code / other agents

Copy a skill folder into your skills directory, e.g. `~/.claude/skills/humaine`.

## Using `humaine`

Ask for a screen to be made "more human", "less AI-looking", "humanish", or ask to apply UX laws. The skill subtracts the tells first, then adds behavior, then checks states and details.

Rules it will apply without being asked:

1. No purple-to-indigo gradients, neon glows or default glassmorphism.
2. No decorative emoji. One line-icon set or plain text.
3. Hierarchy from spacing and type, not a card around everything.
4. Spacing from 4, 8, 12, 16, 24, 32, 48.
5. Neutral surfaces, high-contrast text, one accent for primary actions.
6. Max 3 type sizes and 2 weights per screen.
7. One primary action per screen or section.
8. Reuse tokens and components.
9. Design empty, loading and truncation states.
10. Borders thin and functional.
