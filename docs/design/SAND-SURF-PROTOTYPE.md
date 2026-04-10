# Sand Surf Prototype

## Why this exists
The pilgrimage game design is promising, but still too high-level to answer the most important question:

**does traversing a hostile landscape feel good enough to build a whole game around?**

This prototype strips away route planning, burden lore, camps, and long-form progression.
It focuses on one thing:

**the joy of moving through sand.**

## New branch premise
This is not a full Doomstrolling prototype.
This is a **sand-flow locomotion prototype**.

The goal is to test whether Journey-like dune surfing can be made expressive in 2D using:
- the simulation instincts from LBH
- the shader language and house aesthetic from LBH
- a tiny rider moving through a luminous desert

If this works, it may feed back into Doomstrolling, evolve into a separate traversal game, or become the movement core for a different project entirely.

## Prototype sentence
**A tiny robed figure surfs living dunes through a luminous 2D desert, carving for speed, lift, and flow.**

## What the player actually does
The player rides a small figure across rolling dune courses.

They:
- lean into slopes
- carve to preserve or redirect momentum
- dive into descents to build speed
- jump or catch lift off dune crests
- read sand texture and wind lanes
- chain smooth lines for flow

This is not walking.
This is not hiking.
This is movement-as-pleasure.

## Perspective and camera
Recommended first pass:
- **2D side view**
- large sky, layered dunes, tiny readable rider silhouette
- camera follows with slight look-ahead based on velocity
- vertical framing should preserve a sense of drop and crest

The visual aim is readability first, sublimity second.

## Controls
### MVP controls
- **Left / Right**: lean and carve
- **Hold Down**: dive into slope, reduce lift, build speed
- **Press / Hold Jump**: hop or catch air off dune lips

Optional later:
- **Boost / chant / pulse** if the toy needs an extra expressive verb

The first prototype should prove fun with only three inputs.

## Movement fantasy
The player should feel:
- acceleration on descent
- softness and drag on flats
- lift at dune crests
- graceful redirection through carve input
- loss of speed when taking bad lines
- a readable difference between safe lines and expressive lines

The player should want to say:
**"one more run"**

## Sand behavior targets
The sand should not feel like water with a recolor.
It should feel like a surface that is:
- soft but directional
- flowing but resistive
- supportive on clean slopes
- sticky on flats
- turbulent in wind-cut sections

The shader and sim should sell:
- wake trails
- spray or particulate breakup while carving
- soft ridgeline shimmer
- local turbulence in gust corridors
- subtle terrain motion that makes the dunes feel alive

## Prototype map philosophy
No menu map.
No node graph.
No route-planning layer.

The map is the course itself.

Start with **one continuous authored dune ribbon** that teaches the toy.
Then build 2 to 3 micro-courses that test different pleasures.

## Prototype courses
### Course 1: Golden Dunes
Purpose: prove the core verb

Features:
- broad clean descents
- readable crests
- forgiving lines
- long arcs for carving

Question answered:
Can basic sand surfing feel immediately good?

### Course 2: Windcut Channels
Purpose: add control expression

Features:
- tighter canyons and bowls
- gust lanes that add lift or instability
- more punishing bad angles
- sharper transitions between fast and slow terrain

Question answered:
Can the player feel skill expression instead of just sliding downhill?

### Course 3: Buried Ruins
Purpose: add visual drama and risk/reward routing

Features:
- half-buried stone ribs and arches
- alternate lines through open bowls vs narrow ruins
- terrain interruptions that create launch opportunities
- stronger LBH-style shader drama

Question answered:
Does this movement toy support authored spectacle?

## Physics targets
This does not need realistic sand simulation.
It needs expressive, legible, satisfying rules.

### Core rules
- downhill slope adds momentum
- uphill kills momentum sharply
- carve input trades raw speed for line control
- diving increases acceleration and reduces airtime
- jumping converts stored speed + slope angle into lift
- flat sections punish bad momentum management

### Desired feel
- easy to start moving
- hard to maintain a beautiful line
- satisfying to recover from mistakes
- obvious when the player found the good slope

## Art and aesthetic targets
Use LBH's house style as a starting point, not a prison.

Keep:
- shader-forward visual identity
- strong contrast and atmospheric layering
- abstracted, authored material feel
- visual confidence over realism

Shift:
- from void / cosmic fluid to heat / dust / sky / gold / shadow
- from ASCII harshness to luminous dune clarity where needed
- from cluttered simulation field to spacious flowing composition

This prototype wants beauty, silence, and velocity.

## Audio targets
Minimal and tactile:
- hiss of sand
- cloth flutter
- low wind tone
- impact and spray accents
- occasional musical lift only on big moments

The audio should help the player feel terrain texture and speed state.

## Success criteria
The prototype succeeds if:
1. a player can feel the difference between flat, slope, and crest
2. carving feels intentional, not slippery and random
3. jumping off a dune lip feels earned and joyful
4. the sand looks alive enough to matter
5. a tester voluntarily replays a run for movement pleasure alone

## What to avoid
- treating this like a narrative prototype
- too many systems too early
- procedural noise standing in for authored lines
- heavy UI
- combat, collectibles, or lore clutter
- realistic simulation that feels mushy instead of sharp

## Relationship to Doomstrolling
This is a movement R&D branch.

Possible outcomes:
- it becomes the traversal kernel for a future Doomstrolling region
- it becomes a separate game with its own identity
- it proves a visual and physics language that can be remixed later

The important thing is that it answers a concrete question the larger design docs cannot answer on paper.
