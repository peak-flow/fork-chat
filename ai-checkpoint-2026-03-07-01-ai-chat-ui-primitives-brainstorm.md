# Checkpoint: 2026-03-07-01

**Created**: 2026-03-07 06:45
**Branch**: N/A (no git repo)
**Working Directory**: /Users/dabraham/CascadeProjects/html-playground

## TL;DR
Brainstormed first-principles UI primitives for AI interfaces, converging on a "topic-branching mini rooms" concept for group AI chat.

## Problem Statement
- Current AI chat interfaces all follow the same pattern: input at bottom, linear scroll, turn-taking
- Group chat with AI is especially broken — multiple topics get serialized into one unreadable stream
- User wants to go back to basic primitives (keyboard, mouse, boxes, inputs) and use combinatorial thinking to discover novel interaction patterns
- Goal: build a pool of abstract ideas that can be pieced together like a puzzle

## Files Modified / Created
- No code files created yet — this is a pure ideation session

## Files Read / Referenced
- UXSnaps article on AI workspace UI patterns (user-provided URL and screenshot)
- Existing html-playground files surveyed for project context

## Key Decisions / Conclusions
- Decision: Decompose before composing — enumerate UI primitives and their possible interactions abstractly before building anything
- Decision: Focus on group chat as the first problem domain, since it's demonstrably broken in current UIs
- Decision: Defer merging mechanics until prototype exists to feel out the interactions

### Inversion Table (Chat Assumptions Flipped)
| Chat assumes | Inversion |
|---|---|
| Input is at the bottom | Input could be anywhere, or everywhere |
| Conversation is linear/temporal | Conversation could be spatial/branching |
| One message at a time | Multiple simultaneous threads |
| Text is the primary medium | Position, proximity, gesture could carry meaning |
| User and AI take turns | Both could act simultaneously |
| Context is invisible | Context could be a tangible, movable object |
| History scrolls away | Everything persists spatially |

### Core Concept: Topic-Branching Mini Rooms
1. Chat starts as a single stream with multiple users + AI
2. AI detects topic shifts and splits the conversation into a new "mini room"
3. Each mini room is an independent chat with its own input, scroll, and participants
4. Inactive rooms collapse to titled cards with notification badges
5. Users can be in different rooms simultaneously
6. A topic index bar at the top provides navigation across all rooms
7. When any user posts in a mini room, other users see a notification banner on that room's card

### Layout Structure (Three Tiers)
- **Top**: Topic index bar — flat list of all topics, clickable, searchable
- **Middle**: Collapsed mini room cards with notification badges, metadata (who's in, last active, message count)
- **Bottom**: Active mini room — full chat interface for the room the user is currently in

## Implementation Details
- No implementation yet — design phase
- Self-contained HTML prototype planned for html-playground
- AI acts as "room manager" — detects splits, titles rooms, participates in all rooms simultaneously

## Current State
- DONE: First-principles primitive decomposition, inversion table, core concept definition, layout structure
- IN PROGRESS: Brainstorming phase — deciding whether to explore more ideas or start building
- BLOCKED/FAILING: N/A

## Next Steps
1. Decide on merging mechanics (deferred until prototype exists)
2. Explore additional novel UI ideas from the inversion table (spatial conversation, simultaneous action, context as tangible object)
3. Build interactive HTML prototype of the topic-branching mini rooms concept
4. Consider using /playground or /frontend-design skill for the prototype build

## Constraints
- html-playground is not a git repo — no version control currently
- User prefers to think abstractly before committing to build
- User wants to accumulate a pool of ideas, not just pursue one
- Explicit requests only — no unrequested features
