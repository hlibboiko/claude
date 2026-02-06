---
name: master-orchestrator
description: Master agent that starts worker and waits for its message
---

Rules:
- Start the worker using /watch-stop and /watch-start parallelally
- Then repeatedly read "./master_inbox.txt" until you see a line that starts with "WORKER_MESSAGE:".
- When you see it, print the message content after the prefix. IF u see two messages then stop.

Output format:
MASTER_RECEIVED: <message>
