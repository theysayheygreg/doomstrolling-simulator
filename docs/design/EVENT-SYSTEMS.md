# Event Systems

## What events are for

Events are the texture between camps. Without them, traversal is a movement-feel demo. With them, it's a story you tell yourself about a road that happened to you.

Events should never feel like content gates, quest objectives, or random encounters in the JRPG sense. They should feel like **things the road does to a person who walks long enough.**

## The structural role

The gameplay loop is: prepare → walk → encounter → camp → change → repeat.

Events live in the "encounter" slot, but they bleed into walking and camping. A weather turn during a traverse changes the camp that follows. A roadside discovery changes the narration that night. Events are connective tissue, not discrete units.

## Event families

### 1. Weather turns

Weather isn't just atmosphere — it's an event that changes the leg. A weather turn mid-traverse is the most common and most important event type.

Examples:
- fog rolls in on a ridge, route-finding becomes anxious
- sudden rain turns a manageable path into mud
- wind picks up on an exposed crossing, destabilizing movement
- temperature drops, raising the stakes of the next camp
- a break in clouds after hours of grey — earned beauty

**Design rule:** Weather turns should change what the player is optimizing for, not just apply a debuff. "I was managing pace, now I'm managing visibility" is interesting. "-10% speed" is not.

### 2. Terrain events

The road itself changes. Not scripted setpieces — the landscape asserting itself.

Examples:
- a washed-out trail forces a detour or a risky crossing
- a rockslide blocks the planned route
- a river is higher than expected — ford, bridge, or go around?
- the path splits and neither option has clear markings
- a descent is steeper than the map suggested

**Design rule:** Terrain events should be legible before they happen. The player who reads the ground should see trouble coming. The player who pushes blindly gets caught.

### 3. Discoveries

Things found along the road. Not collectibles — **evidence that the world has history and you're walking through it.**

Examples:
- an abandoned camp with signs of hasty departure
- a mile marker with an unfamiliar notation system
- a shrine with offerings that are fresh — someone else is on this road
- a ruined structure that was once a waystation, now just walls
- a view that opens unexpectedly and recontextualizes the journey
- a strange formation that doesn't match the surrounding geology

**Design rule:** Discoveries should raise questions, not answer them. The game is richer when the player wonders than when the player is told.

### 4. Stranger encounters

People on the road. Rare, brief, significant.

Not quest-givers. Not merchants. Not combat encounters. Just — other people who have reasons to be here, crossing your path for a moment.

Examples:
- a shepherd who warns about the weather ahead
- a returning pilgrim who won't talk about what they saw
- a merchant who shouldn't be this far from civilization
- someone camped alone who offers to share a fire
- a pair of travelers who disagree about the road ahead
- a person who recognizes the burden and reacts — fear, pity, reverence, anger

**Design rule:** Stranger encounters should change the player's emotional state, not their inventory. A conversation that makes you uneasy about the next leg is more valuable than a free ration. Most strangers should appear once and never be seen again.

### 5. Burden events

The burden asserting itself. Not cutscenes — **changes in how the game feels.**

Examples:
- the burden grows warmer overnight, and the player wakes poorly rested
- intrusive thoughts appear in the narration — not the burden "talking," just the player's mind bending toward it
- animals avoid the campsite
- a stream near camp runs slightly wrong — color, temperature, direction
- the player dreams about the destination, and the dream has too much detail
- other travelers notice the burden and change their behavior

**Design rule:** Burden events should escalate gradually. Chapter 2 burden events are subtle (bad dreams, uneasy animals). Chapter 5 burden events are unmistakable (warped landscape, altered perception). The player should be able to trace the arc in hindsight.

### 6. Camp events

Events that happen at camp, changing the rest cycle. Not just "you slept" — the camp has its own texture.

Examples:
- rain starts after you've set up, and the shelter isn't great
- you find a perfect campsite — wind-sheltered, flat, near water
- something moves in the dark and doesn't come closer
- the fire won't catch and you spend the night cold
- you wake to a landscape changed by overnight weather
- a stranger arrives at your camp after dark

**Design rule:** Camp events should affect the next leg. A bad camp means you start the next traverse depleted. A good camp means you start strong. The rhythm of camp-to-traverse should feel like breathing — and some breaths are harder than others.

### 7. Internal events

The player character's mind. Not external stimuli — **internal shifts that the player witnesses through narration.**

Examples:
- the character notices they've stopped thinking about home
- a memory surfaces unbidden, tied to terrain or weather
- the character starts naming landmarks, as if the road is becoming theirs
- doubt — "why am I doing this" — that resolves differently depending on the chapter
- the character realizes they're talking to themselves and doesn't stop
- a moment of unexpected joy — the comedy of exhaustion, the beauty of a good morning

**Design rule:** Internal events are the transformation made visible. They should track the arc from reluctant bearer → road-hardened pilgrim → someone who understands why they're here. They should never be skippable — they're short enough not to need a skip button.

## Event cadence

Too many events and the road feels busy. Too few and it feels empty.

**Target cadence per leg:**
- 1 major event (weather turn, terrain event, stranger encounter)
- 1-2 minor events (discovery, internal moment, small camp event)
- 0-1 burden events (escalating frequency through the journey)

Total events per full playthrough (6-10 hours): roughly 40-60 authored events, remixable per route and randomized in placement. Not every event fires every playthrough — that's replay value.

## Event design principles

1. **Events should change what the player optimizes for.** A weather turn changes your pace priority. A terrain event changes your route. A stranger changes your mood. If an event doesn't change something the player is actively managing, it's decoration.

2. **Events should be legible.** The player should usually see them coming (dark clouds, rough terrain ahead, a figure on the road) and decide how to respond. Surprise events should be rare and meaningful.

3. **Events should compound.** A weather turn + fatigue + bad terrain = a crisis. Individual events are texture. Overlapping events are drama. The system should allow natural compounding without scripting every combination.

4. **Events should respect the chapter.** A funny stranger encounter in Chapter 2 feels right. The same encounter in Chapter 5 would break the mood. Events need chapter-awareness in their tone and stakes.

5. **Events should never require combat.** There is no combat system. Danger expresses through terrain, weather, exhaustion, and the road's hostility — not through enemies.

## Event system architecture (early sketch)

Each event needs:
- **trigger conditions** (chapter, terrain, weather, burden state, fatigue level, time of day)
- **presentation** (narration, visual, audio, movement change, or combination)
- **consequence** (what changes: stamina, morale, route, camp quality, narration state)
- **exclusions** (what events it shouldn't appear alongside)

Events should be authored individually but selected and placed procedurally within authored constraints. The system picks from the pool; the pool is hand-crafted.

## MVP event scope

For the first playable version:
- 5 weather turn variants
- 5 terrain events
- 5 discoveries
- 3 stranger encounters
- 3 burden events (one per macro-region)
- 3 camp events
- 5 internal narration moments

Total: ~29 authored events. Enough to populate a single playthrough without repetition if placed well.
