# AI Brain — AI Group Chat

**Path**: `/Users/dabraham/CascadeProjects/ai-group-chat`
**Purpose**: Radical AI group chat interface exploration — "Topic-Branching Mini Rooms" where AI detects topic shifts and auto-splits conversations into independent rooms.
**Last updated**: 2026-03-11
**Checkpoints consolidated**: 2

---

## What This Project Is For

- Exploring novel AI chat interfaces using first-principles thinking, not copying existing patterns
- Core concept: AI as "room manager" that detects topic shifts and splits group chat into mini rooms
- Prototyping progressive layout patterns (tabs, grid, split, focus, accordion, carousel)
- v3 introduced progressive row compression — older rows shrink to title bars as new rooms appear
- v4 added a sidebar node graph showing topic relationships between rooms

---

## Key Things Built / Done

| What | When | Status |
|------|------|--------|
| First-principles UI decomposition & inversion table | 2026-03-07 | Done |
| Topic-branching mini rooms concept & ADR | 2026-03-07 | Done |
| Visual explainer page (topic-branching-mini-rooms-plan.html) | 2026-03-07 | Done |
| multichat v1 prototype (manual step-through) | Pre-2026-03-07 | Done — superseded by v2 |
| multichat v2 (dynamic grid, auto-resize, sidebar collapse) | 2026-03-09 | Done |
| Layout playground (6 patterns, presets, live prompt) | 2026-03-09 | Done |
| multichat v3 (progressive row compression, no sidebar) | 2026-03-11 | Done |
| multichat v4 (v3 + sidebar node graph with topic links) | 2026-03-11 | Done |
| Choose final layout pattern and build polished prototype | — | Not started |
| Room merging mechanics | — | Deferred until prototyping |

---

## Architecture & Key Decisions

- **Decompose before composing**: Enumerate UI primitives abstractly before designing. Avoid copying existing chat patterns.
- **AI as room manager**: AI detects topic shifts, creates/titles rooms, participates in all simultaneously. Eliminates manual thread creation (Slack's fatal flaw).
- **Auto-sizing grid (v2)**: `Math.ceil(Math.sqrt(count))` for columns — balanced layouts at any room count.
- **Progressive row compression (v3)**: Bottom 2 rows full-size, 3rd from bottom mid-size, 4th+ become title-only bars. No sidebar needed.
- **Tag-based node graph (v4)**: Rooms have topic tags; shared tags create edges in a force-directed SVG graph. Hover/click syncs between graph and room cards.
- **Deferred merging**: Needs tactile prototyping, not theoretical design.
- **6 layout patterns explored**: Tabs, grid, split, focus+sidebar, accordion, carousel.
- **Single-file constraint**: All prototypes are self-contained HTML with inline CSS/JS. Google Fonts CDN only external dep.

### Inversion Table (Chat Assumptions Flipped)

| Chat assumes | Inversion |
|---|---|
| Conversation is linear | Spatial / branching |
| One message stream | Multiple simultaneous threads |
| User and AI take turns | Both act simultaneously |
| Context is invisible | Context is tangible and movable |
| History scrolls away | Everything persists spatially |
| Input at bottom | Input in each room |
| Structure is manual | Structure emerges from AI |

---

## Files & Locations

| File/Path | Purpose |
|-----------|---------|
| `static-rooms-demo.html` | Initial prototype — hardcoded layouts, manual step-through (superseded) |
| `dynamic-grid-rooms.html` | Dynamic grid, auto-resize, add/remove/collapse rooms, sidebar |
| `progressive-compression-rooms.html` | Progressive row compression, no sidebar, click-to-promote |
| `compression-with-topic-graph.html` | Compression layout + sidebar force-directed node graph with topic links |
| `layout-playground.html` | Layout explorer — 6 patterns, controls, presets, live prompt output |
| `concept-explainer.html` | Visual explainer — editorial page with concept overview |
| `2026-03-07-adr-topic-branching-mini-rooms.md` | Architecture Decision Record for the concept |

---

## Tech Stack

- Vanilla HTML/CSS/JS (no frameworks, no build tools)
- Google Fonts CDN (DM Sans, JetBrains Mono, Instrument Serif)
- CSS Grid & Flexbox for layouts
- CSS custom properties for theming (light/dark via prefers-color-scheme)
- SVG for force-directed node graph (v4)
- CSS transitions/animations for room state changes

---

## Connected Projects

| Project | Relationship |
|---------|-------------|
| `/Users/dabraham/CascadeProjects/html-playground` | Original sandbox where these prototypes were created |

---

## Open Next Steps

1. Play with layout playground and decide which pattern(s) to pursue
2. Consider combining patterns (e.g., tabs + grid hybrid, focus mode with tab switching)
3. Build polished final prototype with chosen layout and AI-driven topic splitting simulation
4. Explore remaining inversion table ideas (spatial conversation, context as tangible object, simultaneous action)
5. Design room merging mechanics once prototype provides tactile feedback
6. Refine v4 node graph — consider adding drag-to-rearrange nodes, edge filtering by tag

---

## Constraints & Gotchas

- All artifacts must be self-contained single HTML files
- User prefers abstract first-principles thinking before committing to build
- Explicit requests only — no unrequested features
- User interested in going beyond conventional patterns, not just polishing existing ones
- Laravel Herd uses port 8080 — don't use that for local servers

---

## Session History

| Date | Checkpoint | Summary |
|------|-----------|---------|
| 2026-03-07 | ai-checkpoint-2026-03-07-01-ai-chat-ui-primitives-brainstorm.md | First-principles UI brainstorm, inversion table, mini rooms concept |
| 2026-03-09 | ai-checkpoint-2026-03-09-01-multichat-layout-playground.md | Built visual explainer, v2 prototype, and 6-layout playground |
