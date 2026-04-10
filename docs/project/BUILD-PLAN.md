# Build Plan: Doomstrolling

> Current build phase details and next steps.
> See ROADMAP.md for the full phase map.

---

## Current Build Phase: Phase 0 — Foundation

Pre-production. Getting the project to a state where building can begin.

### Phase 0 Shipped

- Game concept and thesis (SPEC.md)
- Design pillars (PILLARS.md)
- Project structure (first-class docs, LBH-style)

### Phase 0 Next (Queue Order)

1. **Tech stack decision** — Engine (Godot? Unity? custom?), language, renderer. The movement-feel priority heavily constrains this choice. Need fine-grained control over character physics, terrain response, camera, and sound. Heavy engine might fight us; lightweight engine might not give us enough.
2. **Reference research** — Deep look at traversal feel in Death Stranding, Euro Truck, Firewatch, Alan Wake 2, Death Road to Canada, QWOP, Getting Over It, Jalopy. What makes each one's movement feel the way it does? Document in `docs/reference/`.
3. **Art direction exploration** — What does this game look like? Realistic? Stylized? Painterly? The visual register affects what terrain types are legible and how burden reads on screen.
4. **Sound direction** — Footstep audio is load-bearing. If you can't hear the terrain, a pillar fails. Early sound exploration matters more here than in most games.
5. **Movement feel prototype** — The proof-of-concept. One terrain type, one character, pure traversal. No UI, no systems, no content. Just: does walking feel like something?

### Phase 0 Exit Criteria

- Tech stack chosen with rationale in DECISION-LOG
- Reference research documented
- Art and sound direction sketched (not final — directional)
- Movement prototype exists and feels like *something*
