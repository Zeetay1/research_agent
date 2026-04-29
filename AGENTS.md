# Researchagent

## What this repo is

A personal learning and research system built on Oracle AI Database and OCI.

It is optimized for:
- Oracle AI Database on OCI
- Preloaded `agent-memory` and `agent-loop` topic packs
- Interactive XP Builder sessions backed by a real Oracle database

## Core workflow

```bash
python scripts/check_oracle_connection.py
python scripts/load_topics.py
python scripts/demo_smoke.py
python scripts/xp_active.py --json start --topic agent-memory --focus procedural-memory
```

## Important rules

- Do not commit `.env` or wallet files.
- Oracle is the source of truth.
- Obsidian is an optional bonus layer.
