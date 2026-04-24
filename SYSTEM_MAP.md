# SYSTEM_MAP.md

## Relationship With AGENT.md
This file (SYSTEM_MAP.md) is the architectural navigation map.

- SYSTEM_MAP.md defines where things are located and how the current system flows.
- AGENT.md defines how the AI agent should behave while editing, debugging, or reviewing code.

If there is a conflict:
- Follow SYSTEM_MAP.md for architecture, file locations, entrypoints, and runtime flow.
- Follow AGENT.md for execution behavior, coding discipline, safety rules, and response style.
- Do not rewrite architecture unless explicitly requested.

---

## Purpose
This document is the primary navigation map of the system architecture, designed to:
- avoid blind code scanning
- minimize token usage
- enable fast analysis using trace-by-function / trace-by-flow

---

## Mandatory Map Check
At the beginning of every session:
- ALWAYS read SYSTEM_MAP.md
- Use it as the main reference

---

## Strict Exclusions

### Dependencies
node_modules, .venv, venv, env, vendor, target, .gradle, bin, obj, pkg

### Build / IDE / Cache
dist, build, .git, .vscode, .idea, __pycache__, tmp, coverage, .next, .nuxt, .cache

### Artifacts
*.log, *.lock, *.min.*, *.map

---

## Analysis Method

Flow:
Trigger / Entry Point
-> View / UI
-> Client
-> Route / Handler
-> Controller
-> Service / Usecase
-> Repository / Query
-> DB / API / Queue / File I/O

---

## Rules

- Start from entrypoint (main/index/app/server)
- Read only public/exported functions
- Avoid full file reads
- Use function-level tracing

---

## Tech Stack
TBD

---

## Entry Points
TBD

---

## Runtime Flow
TBD

---

## Key Files
TBD

---

## Database Standards
- Minimum I/O
- Efficient indexing
- Avoid N+1 queries
- Optimize joins and filters

---

## File Documentation Rules

Each file must include:
Purpose:
Caller:
Dependencies:
Main Functions:
Side Effects:

---

## Pre-Edit Trace Note

Target file:
Flow:

---

## Token Optimization Rules

- Do not scan entire repo
- Do not read large files fully
- Follow SYSTEM_MAP.md first

---

## Next Step

Provide project files to generate full architecture mapping.
