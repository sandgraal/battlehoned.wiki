# Roadmap

This wiki describes only what is on `main`. Plans and ideas are in the repository:

- [`docs/ROADMAP.md`](https://github.com/sandgraal/battlehoned/blob/main/docs/ROADMAP.md): what is left.
- [`docs/LAB_IDEAS.md`](https://github.com/sandgraal/battlehoned/blob/main/docs/LAB_IDEAS.md): a menu of ideas, not promises.

## Out of scope, permanently

Process memory reads or writes, DLL injection, packet capture or modification, input automation, editing anything under `Data/` or any executable, and bypassing the client's integrity checks. See [Privacy and Safety](Privacy-and-Safety).

## How it is built

Battlehoned is written by Claude Code agents coordinated by a conductor session, while the owner makes the decisions and captures the real test files from the game. Every branch gets an independent review. Details: [`docs/AGENT_WORKFLOW.md`](https://github.com/sandgraal/battlehoned/blob/main/docs/AGENT_WORKFLOW.md) and [`AGENTS.md`](https://github.com/sandgraal/battlehoned/blob/main/AGENTS.md).
