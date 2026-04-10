# Forge Handoff — Sand Surf Prototype

## Objective
Build a tiny playable prototype for **2D sand surfing** using Last Black Hole visual/simulation instincts.

This is not a full Doomstrolling implementation.
This is a focused movement toy to prove whether dune traversal feels good.

## Prototype sentence
A tiny robed figure surfs living dunes through a luminous 2D desert, carving for speed, lift, and flow.

## Build priorities, in order
1. **Movement feel**
2. **Readable dunes and slope transitions**
3. **Shader / material language for living sand**
4. **One strong test course**
5. **Tiny amount of juice, only after movement works**

If movement feel is weak, do not hide it under effects.

## Reuse from LBH
Take inspiration or direct reusable parts from LBH where helpful:
- shader stack and post-process sensibility
- fluid/sim intuition for living material motion
- zero-dependency browser build shape
- local dev server and static-server pattern
- small fast iteration loop

Do **not** drag in LBH complexity that does not serve the toy.
No server authority, inventory, world sim, AI ecology, or extraction scaffolding.

## Recommended tech shape
- browser-first
- zero or minimal dependencies
- single playable page
- one JS entrypoint
- quick local iteration
- optional shader/canvas stack borrowed from LBH patterns

## Camera and presentation
- 2D side-view
- rider silhouette is small but readable
- camera follows with slight look-ahead
- dune lines must be easy to read at speed
- visual hierarchy: slope readability first, beauty second

## Controls
MVP:
- **Left / Right**: lean / carve
- **Down**: dive into slope for speed
- **Jump**: hop / catch air on dune lips

No more than that unless the toy proves it needs another verb.

## Physics targets
The prototype should clearly support:
- downhill acceleration
- uphill slowdown
- carve tradeoff between speed and control
- crest lift / jump arcs
- momentum loss on flats
- obvious good lines vs bad lines

It does not need realistic sand.
It needs satisfying sand.

## Prototype course plan
### Course A: Golden Dunes
Purpose:
- broad forgiving slopes
- teach carving
- prove basic fun

### Course B: Windcut Channels
Purpose:
- tighter lines
- gust lanes or turbulence
- more expression and recovery

### Course C: Buried Ruins
Purpose:
- stone interruptions under sand
- risk/reward lines
- dramatic visual moments

If scope gets tight, ship only **Course A** first.

## Visual targets
The sand should communicate:
- flowing surface motion
- carve spray / wake trail
- luminous desert atmosphere
- ridgeline shimmer
- speed through material response, not just UI meters

If using LBH shader language directly makes the desert unreadable, simplify it.
Readability beats style loyalty.

## Audio targets
Minimal first pass is fine:
- wind bed
- cloth flutter
- sand hiss
- jump / landing accents

Do not overbuild music before the toy feels good silent.

## Non-goals
- no story systems
- no campaign map
- no burden lore
- no camps
- no dialogue
- no UI-heavy progression
- no combat

This is a locomotion prototype.

## Deliverable
A local playable where someone can:
- load in instantly
- surf a dune field
- feel speed, slope, and lift
- replay because the movement itself is pleasing

## Success test
Watch a tester for 60 seconds.
If they naturally start experimenting with lines, trying to preserve momentum, and saying some version of "ohhh" when cresting a dune, the prototype is alive.

## Suggested next step after first playable
Once the toy feels good, then decide whether to:
1. fold it back into Doomstrolling as a region/mechanic experiment
2. turn it into a standalone Journey-like desert game
3. hybridize it with pilgrimage structure later
