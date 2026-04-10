# Doomstrolling Movement Systems

## Design target
The player should say:

"I can feel the ground."

If we do not achieve that, the project does not work.

## Core principle
Walking is not just locomotion between content.
Walking is the content.

That means the movement system needs to make the player constantly read and respond to:
- terrain
- slope
- burden
- weather
- fatigue
- momentum
- risk

## Movement model
The base movement fantasy is not speed, agility, or combat readiness.
It is **maintaining forward progress under strain**.

The player is always balancing:
- efficiency
- safety
- stamina
- time
- footing

## Primary movement states
### 1. Settled walk
Default travel state.
The player has found a sustainable pace.
This is where the game becomes meditative.

### 2. Pressing pace
The player leans into speed or urgency.
Faster progress, higher fatigue, greater footing mistakes, higher risk of arriving depleted.

### 3. Careful footing
Used on scree, mud, narrow ledges, river stones, roots, ice, ash slopes.
Slower movement, greater control, lower stumble risk.

### 4. Climb / scramble
Short bursts of steep ascent or unstable traversal.
Higher exertion, stronger animation and camera response, more immediate terrain feedback.

### 5. Exhausted movement
Not a separate button mode, but an emergent state.
Stride shortens. Recovery slows. Posture changes. The player feels frayed.

## Terrain expression
Each terrain type should alter the full sensory package, not just speed.

### Terrain variables
- traction
- sink / softness
- lateral instability
- stamina tax
- noise profile
- visibility of safe path

### Example terrain identities
- **packed dirt:** stable, readable, baseline rhythm
- **wet grass:** slightly slippery, soft, forgiving
- **forest roots:** catches impatient movement, rewards attentiveness
- **mud:** drains speed and stamina, threatens boot loss and missteps
- **scree:** unstable, noisy, stressful on descents
- **snow:** muffled, variable traction, hidden fatigue cost
- **ash:** dry, uncanny, light but treacherous, psychologically oppressive
- **stone ridgeline:** exposed, honest, punishing in wind

## Slope model
Slope should matter in three ways:
- **speed** goes down uphill and becomes volatile downhill
- **stamina** drains faster on ascent and with heavy burden
- **control** becomes harder on descent, especially on loose terrain

Going downhill should not be "free speed."
That is where slips, knee stress, and bad decisions live.

## Burden effects
Burden changes movement continuously.

It should influence:
- acceleration into a steady walk
- turning radius / body swing
- stumble recovery
- climb efficiency
- downhill braking confidence
- stamina drain under slope
- animation silhouette
- audio of gear shift and breathing

The player should feel overloaded before any UI confirms it.

## Weather effects
Weather is a movement system, not just atmosphere.

### Rain
- reduces traction
- increases mud severity
- lowers visibility
- worsens camp quality later

### Wind
- destabilizes exposed ridges
- changes route desirability
- creates audio pressure and fatigue stress

### Cold
- slows recovery
- punishes overlong exposure
- raises cost of wet conditions

### Fog
- reduces path readability
- makes route-finding more anxious
- increases eerie atmosphere without needing enemies

## Fatigue model
Fatigue should be legible through movement first, UI second.

As fatigue rises:
- stride shortens
- recovery from slips gets slower
- camera sway increases slightly
- breathing changes
- willingness to maintain pressing pace drops
- terrain mistakes become more likely if the player pushes

Important: fatigue should not simply make the game sluggish.
It should make the player adapt.

## Mistake model
The game needs low-level failure that is interesting, not catastrophic.

Examples:
- minor slip
- awkward step that costs stamina
- dropped pace due to bad footing
- brief stumble that nearly becomes a fall
- forced stop to regain balance

Most mistakes should feel like friction, not death.
The player should be learning to read the road, not save-scumming every incline.

## Input philosophy
We do not want 19 hiking buttons.

The player should mostly control:
- direction
- pace intention
- footing mode when needed
- camera / observation
- contextual actions for camps and events

The system depth should come from world response, not control complexity.

## Camera philosophy
Camera is part of the movement model.

It should communicate:
- burden shift
- slope severity
- instability
- exhaustion
- exposure to weather

Third-person is likely strongest because the player can read posture, limp, pack sway, and silhouette change over the journey.

## Progression through movement
The character does not "level up" into power fantasy movement.
They become:
- more efficient at finding rhythm
- better at recovering from terrain mistakes
- more legible to the player
- more physically marked by the road

Late-game movement should feel more knowing, but also more worn.
That tension is important.

## Movement prototype goals
A prototype should prove:
1. flat ground feels good
2. uphill and downhill feel meaningfully different
3. at least 3 terrain types are instantly recognizable by feel
4. burden changes posture and control
5. fatigue changes decision-making without becoming miserable

## MVP system cut
For the first playable version:
- one character controller
- steady pace + push pace + careful footing
- 3 terrain types minimum
- slope sensitivity
- burden state with visible movement impact
- fatigue that affects recovery and stride
- simple weather modifiers
- minor stumble events

## What to avoid
- parkour game feel
- gamey stamina bars dominating the screen
- over-detailed survival spreadsheets
- animation that looks cool but hides footing information
- floaty controller smoothing that erases terrain texture

## Success test
Watch someone play for five minutes with no explanation.
If they start naturally slowing down on dangerous ground, leaning into easy terrain, and talking about the road like it has personality, the system is alive.
