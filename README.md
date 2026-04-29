# Researchagent

A personal knowledge and learning system powered by Oracle AI Database on OCI.

## What it does

- Connects to Oracle AI Database on OCI
- Loads topic packs (agent memory, agent loop)
- Runs interactive XP Builder sessions to test and track understanding
- Debriefs sessions and updates concept scores
- Optionally projects knowledge state into an Obsidian vault

## Requirements

- Python 3.12+
- OCI Free Tier account
- Oracle Autonomous Database on OCI
- Wallet downloaded from the database connection page
- `.env` filled in from `.env.example`

## Setup

```bash
git clone https://github.com/Zeetay1/research-agent.git
cd research-agent
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
```

Fill in `.env`, then run:

```bash
python scripts/check_oracle_connection.py
python scripts/load_topics.py
python scripts/demo_smoke.py
```

## Usage

Start an XP Builder session:

```bash
python scripts/xp_active.py --json start --topic agent-memory --focus procedural-memory
```

Debrief a session:

```bash
python scripts/run_xp_debrief.py --topic agent-memory --latest
```

Refresh Obsidian vault:

```bash
python scripts/refresh_obsidian.py
```

## Optional — Obsidian

1. Download and install **Obsidian**
2. Open the `Researchagent/` folder as a vault
3. Go to **Settings -> Appearance -> CSS snippets**, reload, and enable `researchagent-cognitive-vault`
