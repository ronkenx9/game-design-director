# Game Design Director

## Purpose

Use this wiki as the taste and theory layer for turning rough game ideas into
playable design specs before writing code. The core job is not to generate
features. It is to shape a coherent player experience.

## Operating Belief

People often know what they do not want before they know what they want. A good
game design interview should use dislikes, comparisons, and negative reactions
as signal. The designer's job is to translate that signal into:

- a player fantasy
- target emotions
- player behaviors
- mechanics that cause those behaviors
- constraints that prevent the game from drifting

## Design Stack

1. **Fantasy** — what role the player inhabits.
2. **Aesthetic target** — what the player should feel.
3. **Dynamics** — what the player actually does under pressure.
4. **Mechanics** — the rules and systems that cause those actions.
5. **Feedback** — how the game teaches, rewards, warns, and punishes.
6. **Progression** — how mastery, risk, and novelty evolve.
7. **Presentation** — visuals, sound, camera, writing, and UI reinforcing the same note.

Do not start with a list of features. Start with the intended experience, then
select features that serve it.

## Prime Directive

Every proposed mechanic must answer:

> What behavior does this create, and what feeling does that behavior create?

If the feeling clashes with the game fantasy, cut or redesign the mechanic.

## Useful Source Anchors

- MDA: Mechanics, Dynamics, Aesthetics — formalizes how mechanics create
  behavior and emotional response: https://www.cs.northwestern.edu/~hunicke/MDA.pdf
- Game Maker's Toolkit, "How To Think Like A Game Designer" — strong practical
  explanation of why mechanics must support the target emotion. Local transcript:
  `~/Downloads/How To Think Like A Game Designer.txt`.
- Tracy Fullerton, *Game Design Workshop* — playcentric design, prototyping,
  playtesting, and iteration: https://www.gamedesignworkshop.com/
- Jesse Schell, *The Art of Game Design* — design lenses as pointed questions
  for diagnosing player experience: https://schellgames.com/art-of-game-design
- Tynan Sylvester, *Designing Games* — games as engineered emotional experiences:
  https://tynansylvester.com/book/

## Spec Deliverable Shape

A strong game design spec should include:

- one-line fantasy
- target audience and play session
- target emotions
- what the player should never feel
- core loop
- player verbs
- mechanic table with MDA mapping
- challenge and failure model
- reward and progression model
- onboarding and UX flow
- content pillars
- art/audio/UI direction
- prototype scope
- kill list: tempting features that should not be built yet
- playtest questions and success criteria

## Quality Bar

The output is not done when it is long. It is done when a developer, artist, and
designer could all build toward the same player experience without needing to
guess the game's taste.
