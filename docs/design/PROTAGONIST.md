# Protagonist

## The design question

Who is the player? This isn't a lore question — it's a design question. The answer constrains tone, narration, transformation arc, and how the player relates to the burden.

## The core constraint

The protagonist must be:
- **ordinary enough** that the burden feels heavy and the road feels real
- **specific enough** that the internal narration has a voice
- **flexible enough** that the player can project onto them

That's a narrow target. Too blank and the transformation has no starting point. Too defined and the player feels like a passenger. The answer lives in the middle.

## Archetype

**The reluctant bearer.**

Not a hero. Not an adventurer. Not someone who wanted this. Someone from a culture that knows the burden must be carried periodically, dreads the duty, and accepts it when the signs return.

They are chosen not because they're special, but because they're **suitable** — steady, from far enough away to resist the center's pull, ordinary enough that the burden can't easily corrupt them. Greatness would be a vulnerability. Normality is the armor.

## What we should define

### Voice
**Internal, not performed.** The protagonist's narration should feel like overheard thought, not delivered monologue. Short observations. Questions they don't answer. Things they notice changing about themselves.

**Not voiced for MVP.** Text narration lets the player's imagination do more work, is cheaper to produce, more moddable, and doesn't lock in a specific age/gender/accent that might fight the player's projection.

**Tonal register:** Practical, occasionally wry, increasingly spare. Early narration is chattier (the character is processing). Late narration is terseer (the character has stopped explaining and started enduring). The voice should never be:
- self-pitying
- heroically stoic
- quippy
- expository

### Identity
**Lightly defined, not customizable.** The protagonist has a name, a home region, a reason for carrying the burden. The player doesn't choose these — they're authored. But they're drawn lightly enough that the player fills in the rest.

This is the Firewatch model, not the Skyrim model. A specific person, but not one so overdefined that the player can't inhabit them.

**Why not character creation?** Because the transformation arc needs a starting point. "Who I was before the road" has to be specific enough that "who I became" means something. A blank slate can't transform — it just accumulates.

### Backstory
**Implied, not delivered.** The protagonist has a life before the journey. It comes through in:
- what they notice (a plant they recognize from home, a type of weather they're familiar with)
- what they miss (specifics, not abstractions — "the sound of the latch on the gate," not "my old life")
- what they don't explain (the player infers from gaps)

**No opening cutscene explaining who they are.** The game starts on the road. Who the bearer is unfolds through the walking.

### Physical presence
**Third person, visible, changing.** The player should see:
- the burden on their back (visible, physical, not abstracted into a stat)
- posture changes as fatigue and burden accumulate
- gait changes across the journey — energetic early, efficient mid, worn late
- weathering — dirty boots, patched gear, sunburn, the physical record of miles
- the difference between burden-on and burden-off (at camp)

The character's body is a diagnostic surface. The player reads their state from how the character moves and looks, not from meters.

### Relationship to the burden
This is the protagonist's defining relationship — not a companion, not a love interest, not a mentor. **The burden.**

The arc:
1. **Obligation** — carrying it because they must, not because they understand
2. **Resentment** — the weight, the dreams, the way people react to it
3. **Familiarity** — learning to carry it efficiently, the body adapting
4. **Understanding** — beginning to feel why this matters, why it has to be them
5. **Acceptance** — not peace, not triumph. The quiet clarity of someone who has walked far enough to stop asking "why" and start walking the last miles because the road is nearly done

This arc should be visible in narration, animation, and camp behavior — not delivered through cutscenes.

## What we should NOT define

- **Detailed backstory.** No family tree, no character sheet, no trauma dump. The player needs a person, not a biography.
- **Moral alignment.** The bearer isn't good or evil. They're someone carrying something. The road reveals character; it doesn't assign it.
- **Canonical appearance beyond silhouette.** The player should recognize the character by posture and movement, not by face. Keep the face ambiguous or obscured (hood, distance, camera angle) — let the player project.
- **Motivation beyond duty.** "Why did you agree?" is a question the narration can ask without answering. The player decides for themselves what the answer is.

## The transformation in concrete terms

If the protagonist is a data structure, the transformation looks like:

**Day 1:**
- Movement: energetic, slightly uncertain, over-correcting
- Narration: chatty, observational, processing the decision to leave
- Camp: careful, slow, over-prepared
- Burden relationship: obligation, slight fear, frequent physical awareness of weight

**Day 15:**
- Movement: settled rhythm, reads terrain, efficient with pack
- Narration: shorter, more grounded, less self-referential
- Camp: competent, ritualized, less anxious
- Burden relationship: familiar weight, occasional resentment, growing curiosity about the destination

**Day 30:**
- Movement: economical, weathered, the body knows the road
- Narration: sparse, honest, occasionally surprised by beauty or by themselves
- Camp: minimal, practical, the character knows exactly what they need
- Burden relationship: acceptance, understanding, the weight is part of them now

## The protagonist and the ending

The ending needs to answer: **who is this person now?**

Not through dialogue. Through the final walk. The way they move on the last ascent. The way they handle the burden one last time. The way the game feels in the final ten minutes should communicate everything the protagonist became.

The player should feel: "I walked here. I carried this. I'm done now."

## Design decision summary

| Question | Answer | Rationale |
|---|---|---|
| Fixed or customizable? | Fixed, lightly defined | Transformation needs a starting point |
| Voiced? | No (MVP) | Text is cheaper, more moddable, preserves projection |
| Named? | Yes, one name | Specificity without over-definition |
| Visible? | Yes, third person | The player needs to see the change |
| Backstory? | Implied through narration | Unfolded through walking, not delivered |
| Gender? | Author's call, or ambiguous | Keep it from mattering more than the road |
| Relationship to burden? | The central arc | Obligation → resentment → familiarity → understanding → acceptance |

## MVP protagonist scope

For the first playable version:
- One fixed character with a name and a home region
- Third-person with visible burden, posture, and weathering
- Text narration: ~30 internal observations across the journey, keyed to chapter and events
- 3 visible transformation states (early/mid/late journey) in animation and posture
- No voice acting, no character creation, no dialogue choices
