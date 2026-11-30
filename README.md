# MiroFish Skill

A user-level [DeepSeek Harness](https://github.com/ranxianglei/billion-context) skill for driving the [MiroFish](https://github.com/666ghj/MiroFish) multi-agent scenario-simulation engine over its REST API.

This repo contains the skill definition only — **the full instructions live in [SKILL.md](SKILL.md)**, which is the file the harness reads.

## What the skill does

Runs a five-step workflow against the MiroFish API: set up the scenario, submit it, poll for completion, collect results, and export. It includes a health-check procedure, an endpoint reference, a worked scenario playbook, cost/performance expectations, troubleshooting for common failures, and a validation checklist before you trust a run.

It also documents exporting Planetwood game state as simulation input, and closes with an ethics note on what a multi-agent simulation is and isn't evidence for.

## Quick start

Health check, then follow SKILL.md:

```bash
curl -s http://localhost:8080/health
```

## Version

1.0.0 · MIT · skill type: user-level DSH skill
