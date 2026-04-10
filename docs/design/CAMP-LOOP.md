# Camp Loop

## What camp is

Camp is where the game exhales. The counterweight to traversal. If walking is the verb, camping is the punctuation — the period at the end of a sentence that gives the next sentence meaning.

Camp is not a menu. Not a save screen. Not a resource-optimization puzzle. Camp is **the ritual of stopping.**

## Why camp matters this much

Half the game's soul lives in camp. The transformation thesis depends on it. Walking changes the body — camp is where the player notices what changed. The road does something to you; camp is where you sit with it.

If camp doesn't work, the game becomes a movement-feel tech demo with pretty scenery. If camp works, the game has a heartbeat.

## The camp fantasy

The player arrives somewhere — exhausted, relieved, maybe awed by the location. They stop. They put the burden down. They take care of themselves. They look at where they've been and where they're going. They rest. They continue.

The fantasy is: **the earned rest.** Not luxury. Not optimization. The simple animal pleasure of stopping after a long effort.

## Camp structure

Camp has three phases, and they should flow naturally, not feel like three separate menus.

### Phase 1: Arrival

The transition from walking to camp. This is the exhale.

What happens:
- the player reaches the camp location
- the burden is set down (physically, visually — the character's posture changes)
- the environment shifts — sound opens up, the camera settles, the pace drops
- the player sees the campsite and its qualities (shelter, water, flat ground, exposure)

**Design goal:** Arrival should feel like relief. Even at a bad campsite, stopping should feel better than continuing. The game rewards the decision to stop.

### Phase 2: Tending

The camp activities. Not a task list — **a set of small, satisfying rituals.**

Core camp actions:
- **Fire** — build and tend a fire. Warmth, cooking, light, morale. Weather affects difficulty. Some sites have existing fire pits; some don't.
- **Eat and drink** — consume supplies. Simple — not a cooking minigame. The act of eating after exertion should feel restorative, not transactional.
- **Tend feet and body** — check for blisters, rest sore muscles, dry wet gear. This is where the body's state becomes legible. Not a medical sim — a moment of self-care that communicates wear.
- **Repair gear** — patch what's worn. A torn boot, a fraying strap, a leaking pack. Physical, not menu-driven. The character handles objects.
- **Study the route** — look at the map, consider the next leg, choose the morning's direction. This is where tomorrow's decisions begin.
- **Reflect** — journal, stare at the fire, think. This is where internal narration lives. The character processes the day. Thoughts surface. The transformation becomes conscious.

**Design rule:** No action should take more than 30-60 seconds of player time. Camp is a rhythm, not a management layer. The player should cycle through actions fluidly, not grind through checklists.

**Design rule:** Not every action is available or necessary every camp. A good site might have water and shelter, making some actions trivial. A bad site might force trade-offs (fire vs. shelter vs. rest time). The camp's quality shapes the experience.

### Phase 3: Rest and departure

Sleep (or attempt to sleep), then the morning.

What happens:
- the player sleeps — time passes, stamina recovers (proportional to camp quality)
- camp events may interrupt (something in the dark, rain starting, bad dreams from the burden)
- morning arrives — the player sees the landscape fresh, packs up, shoulders the burden again
- departure: the weight returns, the camera tightens, the road resumes

**Design goal:** The transition from camp to road should make the player feel the burden again. They had a few minutes without it. Now it's back. That contrast is the game's emotional engine.

## Camp sites

Not every camp is the same. The site itself is part of the experience.

### Camp site qualities
- **Shelter** — how protected from weather? Open ridge vs. cave vs. ruined wall vs. tree cover
- **Water** — nearby? Clean? This affects cooking and drinking
- **Flat ground** — comfort of sleep, ease of setup
- **Exposure** — wind, visibility, vulnerability
- **Character** — what makes this place feel specific? A view? A ruin? A stream sound? Old fire rings?

### Camp site types (examples)
- **Sheltered hollow** — good shelter, good rest, limited view. Safe but blind.
- **Ridge overlook** — exposed to weather, but the view is the reward. The player earns the beauty.
- **Ruined waystation** — walls but no roof. Signs that others stopped here. History in the stones.
- **Streamside clearing** — water, flat ground, pleasant. The comfortable camp, when you find one.
- **Cave mouth** — excellent shelter, dark, echoing. The burden might feel louder here.
- **Bare ground** — nothing special. No shelter, no water, no comfort. You stopped because you had to.

**Design rule:** The player should sometimes have to choose between two imperfect camps (the sheltered one with no view, or the exposed one with the view). Camp selection is a meaningful decision when options exist.

## What camp communicates

Camp is a diagnostic surface. It's where the player reads their own state:

- **Fatigue:** how long it takes to settle in, how the character moves at camp
- **Morale:** what the character thinks about, what they notice
- **Burden:** how the character behaves when they set it down and pick it up
- **Journey progress:** how the map looks, what's behind vs. ahead
- **Transformation:** the difference between early-journey camps (nervous, thorough, over-prepared) and late-journey camps (efficient, weathered, knowing)

The player at camp in Chapter 1 and the player at camp in Chapter 5 should feel observably different — in animation, narration, routine speed, and emotional register.

## Camp and the transformation arc

Camp is where the player can feel themselves changing:

**Early camps (Ch 1-2):** Careful, slow, slightly anxious. The character checks everything twice. Narration is about what was left behind, about the strangeness of the road, about whether this was the right decision.

**Mid camps (Ch 3-4):** More efficient. The character knows what they need. Less fuss, more awareness of the environment. Narration shifts to the road ahead, to what the body is learning, to the growing weight of the burden.

**Late camps (Ch 5-6):** Stripped down. The character does what's necessary and nothing more. Sleep is harder. The burden is louder at rest. Narration becomes sparse, honest, stripped of self-pity. The character has become someone who endures.

## What camp is NOT

- Not a crafting station
- Not a shop
- Not a quest hub
- Not a puzzle
- Not a loading screen with flavor text
- Not skippable (but it should be short enough not to need skipping)

## The design cliff to avoid

The risk: camp becomes a chore. The player dreads the camp screen instead of craving the rest.

The fix: camp actions are optional, quick, and satisfying. The player can sleep immediately if they want — they'll just start the next leg in worse shape. The game never forces 5 minutes of maintenance. It invites 2 minutes of ritual.

**The test:** Does the player think "I need to make camp" with relief or with dread? If relief, the system works.

## Camp and the event system

Camp events (from EVENT-SYSTEMS.md) happen during the tending and rest phases:
- Rain starts after setup → shelter quality matters
- Something in the dark → tension without combat
- A stranger arrives → brief social encounter
- The burden acts up → bad rest, uneasy morning

Camp events should be infrequent. Most camps should be quiet. The quiet is what makes the eventful camps meaningful.

## MVP camp scope

For the first playable version:
- 3 camp site types (sheltered, exposed, ruin)
- Core actions: fire, eat, tend body, study route, rest
- Camp quality affects stamina recovery
- 2-3 camp events
- Narration varies by chapter
- Departure sequence (shouldering burden, camera shift, road resumes)

The camp loop should take 2-4 minutes of player time. Long enough to breathe, short enough to maintain momentum.
