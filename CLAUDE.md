# Doomstrolling

## What This Is

A burden-traversal game about what happens to a person during a very long walk. Pilgrimage as labor. The road changes you, and you can feel it in the controls.

Not a "walking simulator" in the genre sense (first-person narrative with WASD). A walking simulator in the literal sense — a sim where the subject being simulated is the act of covering distance under burden, across time, on foot.

## Read These First

Before doing any work, load these into context:
1. `SPEC.md` — the full game spec (start here)
2. `docs/design/PILLARS.md` — design lenses in priority order
3. `docs/project/ROADMAP.md` — where we are and where we're going
4. `docs/project/BUILD-PLAN.md` — current build phase and next steps
5. `docs/project/BACKLOG.md` — deferred work with rationale

## Design Pillars (Decision Lenses)

When making any design or implementation decision, apply these lenses in priority order:

1. **Movement Feel** — Does this make walking feel better? Movement is the game. If the player's relationship to the ground isn't improving, the priority is wrong.
2. **Transformation** — Does the player feel different on day 30 than day 1? Not stats — feel. Controls, camera, sound, pace, posture. The journey must change the player.
3. **Burden as Expression** — Is the weight felt through the senses, not read from a menu? If you have to open a screen to know you're overloaded, the system failed.
4. **Landscape as Text** — Is the environment telling a story? Every region, every mile should communicate mood, history, or meaning through what you see and hear, not through exposition.
5. **Tonal Range** — Can this moment be funny, eerie, beautiful, or grueling? The game must not lock into one register. The road has weather, and so does the mood.
6. **Honest Simulation** — Does the system respect the player's intelligence? No fake difficulty, no hidden dice, no systems that pretend to be deeper than they are. If the player can feel the simulation is lying, trust is broken.

## Important Constraints

- **Movement feel is 60% of the tech budget.** One perfect mile > 100 flat ones.
- **Systems should be felt, not managed.** Euro Truck works because you steer, not because you spreadsheet.
- **The opening 15 minutes are a marketing asset.** Design them like a cold open, not a tutorial.
- **Solo developer + agent army.** Scope accordingly. Depth over breadth.
- **The sentence that sells the game:** "It's a game where you walk a very long way and by the end you're a different person." Everything serves that sentence.

## Git Rules

- Commit after every meaningful change. Don't batch.
- Commit message format: `[area]: [what changed]` — e.g. `movement: terrain friction per ground type`
- Prefix docs-only commits with `docs:`
- Prefix design decisions with `design:`

## Documentation Workflow

After completing work:
1. Update `docs/journal/CHANGELOG.md` with what changed and why
2. If a design decision was made, add an entry to `docs/journal/DECISION-LOG.md`
3. If the build plan changed, update `docs/project/BUILD-PLAN.md`
4. If work was deferred, add it to `docs/project/BACKLOG.md` with rationale
