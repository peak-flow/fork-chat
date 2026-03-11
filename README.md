# AI Group Chat

A radical rethink of group AI chat interfaces.

## The Problem

Every group AI chat I've tried has two fundamental problems:

### 1. AI doesn't talk like a person
The AI acts like a helpful encyclopedia, not a conversation partner. Ask it anything and it dumps a wall of text — bullet points, headers, exhaustive explanations. Real people don't talk like that. In a group conversation, this kills the flow. You want back-and-forth, not a lecture.

### 2. Conversations branch but the UI doesn't
Group conversations naturally go off on tangents — someone picks up on a point the AI made, another person asks a follow-up, and suddenly you're three topics deep with no way to track any of them. The linear chat scroll forces everything into one stream and it becomes unreadable fast.

## The Idea

**Collapsible AI responses**: Instead of walls of text, AI responses show a short summary by default. Expand to see the full detail if you want it. This keeps the conversation flowing like an actual conversation.

**Auto-forking conversations**: When a topic branches — whether from something the AI said or something another person brought up — the conversation forks into its own space. You can follow any branch, see where things diverged, and navigate between threads of the conversation.

The AI acts as a "room manager" — it detects when topics shift, creates new branches, titles them, and participates in all of them simultaneously. No manual thread creation required.

## Screenshots

### Dynamic grid with collapsible sidebar
Topics split into independent rooms on a dynamic grid. Collapsed rooms sit in the sidebar with notification badges.

![Dynamic grid rooms](add-topics.png)

### Progressive compression
As new rooms appear, older ones compress to title bars — keeping everything visible without a sidebar.

![Progressive compression](progressive-compression.png)

### Compression with topic graph
Same compression layout plus a force-directed node graph showing how topics relate to each other.

![Compression with topic graph](progressive-compression-with-nodes.png)

## Status

Prototyping phase. Exploring layout patterns and interaction models through self-contained HTML prototypes.

## Prototypes

| File | Description |
|------|-------------|
| `static-rooms-demo.html` | Initial hardcoded layout prototype with sidebar and room cards |
| `dynamic-grid-rooms.html` | Dynamic grid that auto-resizes as rooms are added/removed/collapsed |
| `progressive-compression-rooms.html` | Older rooms shrink to title bars as new ones appear — no sidebar needed |
| `compression-with-topic-graph.html` | Progressive compression + sidebar node graph showing topic relationships |
| `layout-playground.html` | Interactive explorer for 6 layout patterns (tabs, grid, split, focus, accordion, carousel) |
| `concept-explainer.html` | Visual explainer of the topic-branching mini rooms concept |
