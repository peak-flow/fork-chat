# ADR: Topic-Branching Mini Rooms for Group AI Chat

**Status**: Proposed
**Date**: 2026-03-07
**Context**: Brainstorming novel AI interface patterns

## Context

Group chat with AI is fundamentally broken. When 2+ users converse with an AI, topics shift naturally but the interface forces everything into a single linear scroll. The AI follows every tangent, and the conversation becomes unreadable. Existing threading models (Slack threads, Discord forums) require manual action to create and are treated as secondary spaces — conversations go there to die.

## Decision

Design a "topic-branching mini rooms" interaction model where:

1. **AI-driven splitting**: The AI detects when a topic shift occurs and automatically splits the conversation into a new mini room, assigning it a title. No manual thread creation required.

2. **Independent mini rooms**: Each topic branch becomes a self-contained chat room with its own input field, scroll history, and active participants. Users can be in different rooms simultaneously.

3. **Collapse and notify**: Inactive rooms collapse to titled cards showing notification badges. When any user posts in a room, other users see a notification banner on that card.

4. **Topic index navigation**: A persistent index bar at the top lists all topic rooms, enabling quick navigation as the number of rooms grows. Supports search and metadata (participants, last active, message count).

5. **Three-tier layout**:
   - Top: Topic index bar
   - Middle: Collapsed room cards with badges
   - Bottom: Active room (full chat interface)

## Consequences

### What this solves
- Group AI chats stay readable — each topic has its own focused space
- Users don't have to manually organize — the AI handles structure
- Multiple conversations can happen in parallel without interference
- Navigation scales via the topic index

### What this defers
- **Merging mechanics**: When topics converge, how should rooms merge? Options include manual drag-merge, AI-suggested merge, cross-references, or overlapping messages. Deferred until prototype provides tactile understanding.
- **Room lifecycle**: When should rooms archive? Can they be pinned? Deleted? To be explored.
- **AI behavior per room**: Should the AI have different context/personality per room? Or maintain global awareness?

### What's novel
- The AI is the room manager, not just a participant. It creates structure from conversation flow.
- Unlike Slack threads (user-created, hidden, static), these are living spaces that notify and stay visually present.
- Unlike tab-based UIs, the structure emerges organically from the conversation rather than being pre-defined.

## Alternatives Considered

| Alternative | Why not (yet) |
|---|---|
| Spatial/mind-map layout | Higher complexity; branching rooms can evolve toward this later |
| Split-screen side-by-side rooms | Good for power users; could be added as an expansion of the card model |
| Linear chat with topic markers | Doesn't solve the core problem — still one stream |
| Manual thread creation (Slack model) | Adds friction; users don't do it; threads become graveyards |

## Origin

Derived from a first-principles decomposition of UI primitives (keyboard, mouse, boxes, inputs) and systematic inversion of chat interface assumptions. Part of a broader exploration of novel AI interaction patterns.
