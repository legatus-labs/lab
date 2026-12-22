# Lab

Small versions of the pieces inside an agent runtime, built by hand to understand them.

This is not a product and nothing here is meant for production. For each piece, the goal is to
build it small, break it on purpose, and then compare it with a real one.

| Piece | What gets built | The real one |
|---|---|---|
| [01-agent-loop](01-agent-loop/) | An agent loop with 4 tools and no framework | Pydantic AI |
| [02-sandbox](02-sandbox/) | A process isolated by hand with Linux namespaces and limits, then the same with gVisor | Docker, E2B |
| [03-durable-engine](03-durable-engine/) | Step log, queue, lease, heartbeat and fencing on Postgres, with a crash test | Temporal |
| [04-engine-in-pydantic-ai](04-engine-in-pydantic-ai/) (optional) | The engine of piece 3 plugged into Pydantic AI | Temporal in Pydantic AI |

## Rules
1. The code of each piece is written by hand.
2. A piece is done when it runs and its README answers four questions: what problem it solves, how
   this version works, how it was broken, and what the real one does better.
3. No product imports this repository.

## Status
No piece is built yet.

License: [Apache-2.0](LICENSE).
