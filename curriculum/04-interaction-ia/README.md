# Module 04 — Interaction design & information architecture

**Goal:** Define structure, flows, and states so the product is understandable under real conditions — not only on a happy-path marketing screen.

## Learning outcomes

- Map task flows and alternative paths  
- Organize content/navigation with clear IA  
- Design for **states**: empty, loading, error, success, permission denied, partial data  
- Write interaction notes engineers can implement  

## Core ideas

### Information architecture

How content and features are grouped, labeled, and found.

Practices:

- Card sorting (even with 3–5 people informally)  
- Sitemap / app map  
- Navigation principles (progressive disclosure, clear labels, wayfinding)

### Interaction design

How people accomplish tasks over time: inputs, feedback, modes, errors.

Practices:

- User flows (not only page maps)  
- Wireframes at low fidelity first  
- Component behavior notes (what happens on click / failure / retry)

### Systems thinking (engineers: lean in)

- Source of truth for data  
- Latency and offline  
- Permissions and multiplayer / multi-role  
- Idempotency of destructive actions  
- Undo, confirmations, audit trails when stakes are high  

## Exercises

### A — Flow before screens

Draw the primary task flow with:

- Entry points  
- Decisions  
- Success  
- Failures and recovery  

### B — Screen inventory

List every screen/view you need for the prototype scope. Ruthlessly cut anything not required to test the core job.

### C — State matrix

For 2–3 critical screens:

| Screen | Empty | Loading | Error | Success | Edge |
|--------|-------|---------|-------|---------|------|
| … | | | | | |

### D — Low-fi wireframes

Grayscale, boxed layouts, real content where possible (no “lorem” for critical labels). Annotate interactions.

## Ship criteria

- [ ] Primary + secondary flows documented  
- [ ] App map / IA for in-scope areas  
- [ ] Wireframes for core tasks  
- [ ] State matrix for critical screens  
- [ ] Open questions list for engineering / research  

## Fidelity rule

If you are polishing colors before flows are stable, stop and go lower fidelity.

## Next

→ [Module 05 — Prototyping](../05-prototyping/)
