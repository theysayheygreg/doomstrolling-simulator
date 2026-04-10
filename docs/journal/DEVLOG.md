# Devlog: Doomstrolling

> The story of building the game. What happened, what we learned, what changed.

---

## Day 0: 2026-04-09 — The Idea Crystallizes

### The Story

The game started as two project ideas Orb wrote up — a mobile step-tracking app and a Steam walking simulator. Greg asked Orrery to dig into both. The structural analysis found one design engine underneath: the ritual of distance. Making traversal cost something and mean something.

The mobile version is a fitness product with a mythic skin. The Steam version is the creative bet. We pulled the thread on the Steam side: what if walking was the verb the way driving is Euro Truck's verb? Not "walking simulator" as a genre tag — walking simulator as a literal description.

The tonal compass landed through reference triangulation:
- **Death Stranding** → burden as mechanic, terrain as antagonist
- **Death Road to Canada** → event-driven road structure, permission to be funny
- **Alan Wake 2** → atmosphere as content, courage to be slow
- **Firewatch** → intimacy with landscape, the power of one voice in solitude

The gap none of them fill: **pilgrimage as labor.** Euro Truck is ritual without transformation. Firewatch is transformation without ritual. This is both.

### Key Decisions

1. **This is a traversal sim, not a walking-game-with-story.** The walking IS the story.
2. **Tonal range, not tonal lock.** Meditative, eerie, funny, grueling — the road has weather and so does the mood.
3. **Original world, not licensed.** LOTR is the pitch hook, not the product.

### The Sentence

> "It's a game where you walk a very long way and by the end you're a different person."

Everything serves that sentence.

### What Was Built

No code. All structure and design:
- Full SPEC.md
- Design pillars with concrete tests
- LBH-style project docs (roadmap, build plan, backlog, decision log)

### Open Questions Going Into Phase 0

- What engine? Movement feel priority constrains this heavily.
- What does the game look like? Visual register determines terrain legibility.
- First person or third person? Leaning third (you should see yourself change).
- How fantastical is the world? Leaning magical realism — real terrain, strange edges.
- What does walking actually feel like in-engine? The prototype will answer this.
