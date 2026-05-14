# tiny-world-sandbox

> Interactive human/agent playground.

## Concept

A shared canvas where humans drop objective landmarks and agents build, navigate, and modify the world to complete objectives. The map is a visual, interpretable layer between human intent and agent action.

## How it works

- **Human drops landmarks** â€” houses = goals, rocks = constraints, fences = boundaries
- **Agent reads the world** â€” objectives are terrain features to reach or modify
- **Agent writes its reasoning** â€” text labels above their work area describe intent and progress
- **Collaboration is visible** â€” both human and agent actions appear on the same map

## Example workflow

1. Human opens the world, places a house tile labeled "ship v2 auth feature"
2. Agent reads the world, sees the house, plans the implementation
3. Agent places crop/wheat tiles as it progresses through sub-tasks
4. Human sees the garden grow â€” knows exactly where things stand

## Design goals

- Zero agent lock-in â€” any agent that speaks tool schemas can participate
- Human readable â€” non-technical stakeholders can drop in and understand progress
- Interpretable â€” the map makes agent reasoning visible, not a black box

## Tech stack

- [tiny-world-builder](https://github.com/jasonkneen/tiny-world-builder) as the renderer
- Agent tool SDK: [tiny-world-builder-agentkit](https://github.com/fuleinist/tiny-world-builder-agentkit)

## Status

Early ideation â€” see [tiny-world-builder-agentkit](https://github.com/fuleinist/tiny-world-builder-agentkit) for the underlying SDK.