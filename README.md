# Human AI Cockpit

Hand a project from one human or AI collaborator to another with its sources, open questions and next decision. Run the synthetic handoff on Python 3.11 or newer.

```sh
python -B tools/demo.py
python -B -m pytest -q tools tests
```

| Task | Entry point |
| --- | --- |
| Scale up a new seat with exact terms | [Harmonizer Lexicon](https://github.com/kupitzc/harmonizer-lexicon) (`python -B tools/lexicon.py brief`) |
| Try a handoff | [First run](FIRST_RUN.md) or [offline browser example](flagship/handoff/Human-AI-Cockpit.html) |
| Set up a workspace or a personal notebook | [Workspace](WORKSPACE.md) · [Onboarding](ONBOARDING.md) |
| Plan work and coordinate seats | [Campaigns](docs/CAMPAIGNS.md) · [Seat calls](docs/PROJECT_CALLS.md) · [Swarm protocol](docs/SWARM_PROTOCOL.md) |
| Review an idea, source, or result | [Specialist skills](SKILL.md) |
| Verify a project guide across tools | [Harmonizer guide format](docs/PROJECT_CALLS.md#portable-guide-verification) · [True Digital Commons receiver](https://github.com/kupitzc/true-digital-commons/tree/main/bridges/project_guide) |
| Build portable distributions | [Harmonizer packer and releases](https://github.com/kupitzc/harmonizer-protocol#readme) |

The public edition contains the reusable software, schemas, empty templates and synthetic examples. Keep populated profiles, operator messages and working research in their owner's workspace. The [export check](tools/check_public_history.py) inspects known private directory names in reachable Git trees.

The tools and skills are drawn from the [maintained protocol source](https://github.com/kupitzc/harmonizer-protocol/tree/8291e5e5cd03ebee637a0a92454c4ab7c6fec056/cockpit). Source is licensed under [Apache 2.0](LICENSE). The preview includes the font licenses beside the font files. Historical promotional images may show an earlier price. This edition is free.
