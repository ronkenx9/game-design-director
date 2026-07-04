# Game Design Director

Codex skill for turning rough game ideas into coherent game design specs before
writing code.

This is intentionally not a code-generation skill. It helps an agent interview a
user, extract taste from references and dislikes, apply MDA/player-psychology
reasoning, and produce a playable design spec with prototype scope and a
do-not-build-yet list.

## Install

Copy this repo folder into Codex skills:

```bash
cp -R game-design-director ~/.codex/skills/game-design-director
```

Then start a new Codex session and invoke:

```text
Use $game-design-director to turn my rough game idea into a coherent design spec before coding.
```

## Contents

- `SKILL.md` — installed skill workflow and gates
- `references/` — interview flow, MDA notes, question bank, examples, spec template, source anchors
- `agents/openai.yaml` — UI metadata for Codex skill listing
- `brain/` — optional Second Brain wiki/support copies for long-term knowledge bases

## Design Rules

- Do not jump to implementation or code.
- Do not produce a feature list without player behavior and feeling.
- Ask one question at a time when the idea is unclear.
- Use the Spec Gate before producing a final design spec.
- Use a Spec Stub when the user asks for a full spec too early.
- Hand off to a build workflow only after the user approves the design.

## Source Anchors

- MDA framework by Hunicke, LeBlanc, and Zubek
- Game Maker's Toolkit design analysis
- Tracy Fullerton's playcentric design approach
- Jesse Schell's design lenses
- Tynan Sylvester's emotional-engineering framing
