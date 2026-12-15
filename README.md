# Human AI Cockpit

Coordinate Claude, Codex/ChatGPT, Antigravity/Gemini, local Ollama, and free-tier worker models on one shared body of work — with hard private/public/local-only boundaries, zero-dependency Python 3.11+ tools, live RGB allocation & CPU/GPU telemetry, and verifiable cross-model handoffs.

## Plug In & Activate in 5 Minutes ([full walkthrough](GETTING_STARTED.md))

```sh
# 1. Guided setup: sets HZM_ROOT outside Git, private/public/local-only boundaries,
#    out-of-repo auth vault, human campaign drop-box, and probes your installed AI CLIs.
#    Interactive prompt lets you pick [1] Manual copy-paste OR [2] Open the floodgates
#    (or pass --floodgates directly to auto-install global hzm-* commands + launch HUD).
python -B tools/cockpit_init.py

# 2. Launch (or reopen) the silent Live RGB Alloc, CPU/GPU & Campaign HUD (http://127.0.0.1:8787/)
python -B tools/cockpit_hud.py --detach   # or just `hzm-hud` after --floodgates

# 3. (Optional) Arm free-tier worker models (Groq, Cerebras, OpenRouter, Ollama, etc.)
python -B tools/free_swarm.py add-key --vendor groq
python -B tools/free_swarm.py probe --live

# 4. (Optional, private session only) Run Knowledge Mapper & Codify Your Cognition
#    -> see GETTING_STARTED.md Step 4 for the copy-paste private calibration prompt

# 5. Rehearse a synthetic two-editor handoff or run the offline test suite anytime
python -B tools/demo.py
python -B -m pytest -q tools tests
```

## Entry Points

| Task | Entry point |
| --- | --- |
| **Stand up your own cockpit (1 → 5)** | **[Getting Started](GETTING_STARTED.md)** · `python -B tools/cockpit_init.py` |
| **Watch live alloc, CPU/GPU & campaigns** | `python -B tools/cockpit_hud.py --detach` (`--stop` / `--once`) |
| **Calibrate personal knowledge & thinking** | [Knowledge Mapper](skills/knowledge-mapper/SKILL.md) · [Codify Your Cognition](skills/codify-your-cognition/SKILL.md) · [Personal setup](ONBOARDING.md) |
| **Scale up a fresh AI seat in 30 seconds** | [Harmonizer Lexicon](https://github.com/kupitzc/harmonizer-lexicon) (`python -B tools/lexicon.py brief`) |
| **Fan out subtasks to 11 free-compute vendors** | `python -B tools/free_swarm.py catalog` · [Workspace guide](WORKSPACE.md) |
| **Shared auth vault & human-approved publishing** | `python -B tools/publish_gate.py probe` · [Workspace guide](WORKSPACE.md) |
| **Route rough human notes & seat directives** | `python -B tools/campaign_inbox.py status` · [Workspace guide](WORKSPACE.md) |
| **Try a synthetic two-editor handoff** | [First run](FIRST_RUN.md) · [offline browser example](flagship/handoff/Human-AI-Cockpit.html) |
| **Plan work, seat calls & swarm control** | [Campaigns](docs/CAMPAIGNS.md) · [Seat calls](docs/PROJECT_CALLS.md) · [Swarm protocol](docs/SWARM_PROTOCOL.md) |
| **Review an idea, source, or scientific claim** | [Specialist skills](SKILL.md) |
| **Verify zero private leaks before pushing** | `python -B tools/check_public_history.py <public-repo>` |
| **Build portable distributions & `hzm check`** | [Harmonizer Protocol](https://github.com/kupitzc/harmonizer-protocol#readme) |

The public edition contains the reusable software, schemas, empty templates and synthetic examples. Keep populated personal profiles, operator messages, auth vaults and working research strictly in your own private workspace. The [export check](tools/check_public_history.py) inspects known private directory names across reachable Git trees.

The tools and skills are synced from the [maintained protocol source](https://github.com/kupitzc/harmonizer-protocol/tree/main/cockpit). Source is licensed under [Apache 2.0](LICENSE). The preview includes the font licenses beside the font files. Historical promotional images may show an earlier price. This edition is free.
