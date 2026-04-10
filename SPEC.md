# Doomstrolling — Game Spec

> A burden-traversal game about what happens to a person during a very long walk.

## The Pitch

Walking simulator in the literal sense — a sim where the subject being simulated is the act of a long journey on foot. Route planning. Terrain reading. Pace management. Burden. Weather. The slow shift from pleasant to grueling to transcendent that real long-distance walkers describe.

The road changes you, and you can feel it in the controls.

## Tonal Compass

| Reference | What we take | What we leave |
|---|---|---|
| Death Stranding | Burden as mechanic, terrain as antagonist, the feel of weight shifting | Menu overhead, network systems, lore density |
| Death Road to Canada | Event-driven road structure, tonal permission to be funny, randomized pressure | Roguelike combat, pixel-art register |
| Alan Wake 2 | Atmosphere as content, landscape-as-text, courage to be slow | Horror framing, combat loop |
| Firewatch | One voice + one landscape + solitude, intimacy with place | Walking-as-vehicle-for-dialogue (here walking IS the point) |

The blend: **meditative, eerie, funny, and grueling — sometimes in the same mile.** Not locked into one tone. The journey has weather, and so does the mood.

## Core Fantasy

"I walked a very long way and I am not the same person I was when I started."

Not "I delivered the package." Not "I solved the mystery." Not "I defeated the boss." The transformation IS the destination. The game ends when the walk ends, and what changed is you.

## Core Loop

1. **Plan** — choose route, manage gear, decide pace and ambition for the next leg
2. **Walk** — traverse terrain under burden, read the ground, manage stamina and morale in real time
3. **Encounter** — events happen to you while you're just trying to get there. Weather turns. Strangers appear. The landscape says something. Some encounters are choices, some just happen.
4. **Camp** — recover, repair, cook, journal, tend injuries, plan the next leg. The ritual of stopping.
5. **Change** — the player character and the experience of playing shift over time. Day 1 feels different from day 30. Not because you leveled up — because you're tired differently, carrying differently, seeing differently.

## The Three Load-Bearing Systems

### 1. Movement Feel
This is the game. If walking feels like a character sliding across a plane, it's dead. The player's feet should read the ground — mud gripping, gravel shifting, gradient pulling, ankle rolling on scree, snow compacting. Movement feel gets 60% of the tech budget. One perfect mile is worth more than a hundred flat ones.

**Day 1 vs. Day 30:** The controls themselves evolve. Early in the journey, the character moves with energy and impatience. Deep into the journey, the movement becomes steadier, more efficient, more attuned to terrain — but also more fragile. Blisters, muscle fatigue, and worn gear all express through how the character moves, not through a stats screen.

### 2. Burden
What you carry changes how you move, how fast you tire, what you can reach, and what you have to leave behind. Burden is physical (pack weight, gear condition, food/water) and psychological (morale, loneliness, doubt, stubborn purpose).

The system should be **legible without being interactive.** You feel the burden through the camera, the animation, the sound, the pace — not through a spreadsheet. Euro Truck works because you steer the truck, not because you optimize the fuel economy spreadsheet. Same principle.

### 3. The Road as Text
The landscape isn't backdrop. It's the story being told. A mountain pass isn't a level — it's a chapter. A river crossing isn't a puzzle — it's a turning point. The environment communicates mood, history, danger, and beauty through what you see, hear, and feel underfoot.

Narration exists but should feel internal — thoughts, not exposition. The character notices things. Remembers things. Starts talking to themselves around day 15. Folklore, fragments, radio signals, overheard conversations at waypoints. The world has texture that accumulates.

## What Makes This Its Own Thing

**Pilgrimage as labor.** The Camino de Santiago. The Pacific Crest Trail. Frodo's march. The idea that walking a very long way changes you, and the game simulates that change — not just the distance.

Euro Truck is ritual without transformation. Firewatch is transformation without ritual. This is both.

## The Cult-Hit Path

This game finds its audience through streamers or not at all. The first 15 minutes need to be immediately watchable — the hook, the tone, the "wait, the whole game is *walking*?" moment. The opening is a marketing asset, not a tutorial. Design it like a cold open.

**The joke is the hook. The sincerity is the game.** People click because "lol a walking sim." They stay because somewhere around hour 3 they realize they care about getting to the end of the road.

## Atmosphere and Tone

- Somewhere between a cozy labor game and a melancholy pilgrimage film
- The game can be funny — gallows humor, absurd encounters, the comedy of exhaustion
- The game can be eerie — fog, ruin, the feeling of being watched, landscapes that don't quite make sense
- The game can be beautiful — sunrise after a miserable night, arriving at a vista after a blind climb
- The game should never be ironic. The sincerity is what makes the humor land.

## Journey Structure

Not open world. A **route** — chosen from several, or generated. The journey has a beginning, a middle, and an end. It takes real-time hours (maybe 8-15 for a full playthrough). The route passes through distinct regions with different terrain, weather, mood, and encounter tables.

Replay comes from:
- Multiple routes with different character, difficulty, and tone
- Randomized encounters and weather within the route structure
- Challenge modes: ultralight, winter crossing, barefoot, relic-bearer
- Custom routes / workshop / mod support
- The journey genuinely plays differently depending on the choices you make and the luck you draw

## MVP Scope

The minimum game that proves the thesis:
- One complete route (6-10 hours), three distinct regions
- Movement system that feels genuinely good on varied terrain
- Burden system (physical only for MVP — pack weight, gear, food/water)
- Basic weather (rain, wind, temperature, fog)
- Camp loop (rest, eat, repair, plan)
- Event/encounter layer (20-30 encounters, mix of scripted and random)
- Internal narration system (text-based for MVP, voice is a stretch goal)
- Saveable long-haul progression
- One difficulty setting that's honest

## Open Design Questions

1. **Perspective:** First person, third person, or switchable? First person is more immersive. Third person lets you see the burden, the limp, the transformation. Switchable is expensive. Leaning third person — you should be able to *see* yourself change.
2. **Companions:** Solo only for MVP? A dog? A stranger who walks with you for a while? Companions change the silence, and the silence is important. Probably solo first, companion as a major post-MVP feature.
3. **Fantasy vs. realism:** The terrain and the body should feel real. The world around you can be strange. Not high fantasy — more like magical realism. The road is real. What you encounter on it doesn't have to be.
4. **Music:** Mostly ambient and diegetic? Or a composed score? Leaning ambient — the soundscape should be the terrain, not a soundtrack telling you how to feel. Music for key moments only.
5. **Title:** "Doomstrolling" is a great working title. Strong hook, immediately searchable, the wordplay does marketing work for free. Might be the real title. Might not.

## Tech Considerations (early)

- Movement feel is the priority — whatever engine, the traversal physics need to be the best thing about the game
- Terrain system needs to support varied ground types with distinct movement feel per type
- Weather system needs to affect movement, visibility, mood, and camp quality
- Save system needs to handle long-haul state gracefully (mid-journey saves, camp saves)
- Mod/workshop support is a retention multiplier if the game finds an audience

## The Sentence

If you tell someone about this game, the sentence that sells it is:

> "It's a game where you walk a very long way and by the end you're a different person."

Everything in the design should serve that sentence.
