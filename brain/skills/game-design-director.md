# Game Design Director Skill

## Purpose

Use the installed Codex skill at:

`~/.codex/skills/game-design-director/SKILL.md`

This skill turns rough game ideas into full design specs before coding. It is
for game direction, player psychology, MDA analysis, core loops, UX, game feel,
progression, prototype scope, and playtest planning.

## Trigger

Use it when the user says things like:

- "I have a game idea"
- "help me design the game"
- "turn this into a GDD"
- "what should the mechanics be?"
- "make this feel better"
- "ask me questions until the game is clear"

## Brain References

- `~/brain/wiki/game-design-director.md`
- `~/brain/wiki/game-design-mda-player-psychology.md`
- `~/brain/wiki/game-design-question-bank.md`

The installed skill also bundles its own question bank at:

`~/.codex/skills/game-design-director/references/question-bank.md`

It also bundles calibration examples at:

`~/.codex/skills/game-design-director/references/examples.md`

## Operating Rule

Do not jump to code. First clarify:

- player fantasy
- target emotions
- player behaviors
- mechanics that create those behaviors
- loop and progression
- failure/reward model
- prototype scope

Every substantial design spec should include a "Do Not Build Yet" section.
Do not produce a final full spec until the skill's Spec Gate is satisfied. Once
the user approves a spec, hand off implementation planning to the
`vibecoding-gamedev` workflow instead of coding directly from the design skill.
