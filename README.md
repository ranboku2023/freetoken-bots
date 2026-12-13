# FreeToken-Bots

Discover and verify **zero-priced OpenRouter models** for AI agent workflows — with a hard rule: **never route to a paid model by accident.**

Free models on OpenRouter are a moving target. Models get delisted, repriced, or quietly renamed, and a model ID missing its `:free` suffix routes to the *paid* variant of the same model. FreeToken-Bots is a small, standard-library-only Python tool that scans the OpenRouter catalog, verifies which models are genuinely free (prompt and completion pricing both exactly zero, including request/cache prices), and resolves model IDs fail-closed against the latest scan.

## Why fail-closed?

A hand-typed model ID is never trusted:

- An exact verified-free ID is used as-is.
- A missing `:free` suffix is auto-corrected **loudly** — dropping it silently bills you for the paid variant. This exact mistake cost a live call once.
- Any other ID is refused outright.
- A stale scan (older than 24h) is refreshed before resolving.

## What counts as eligible

For child-agent workloads, a model must be:

- **Free** — `pricing.prompt == 0` and `pricing.completion == 0`, with any explicit request/cache prices also zero. Free eligibility is dynamic, not a permanent promise.
- **Tool-capable** — `tools` in `supported_parameters`. An ordinary completion probe is not proof of tool support; probe tool-calling separately before production use.
- **Flagship-sized, verified** — only independently verified total-parameter counts ≥100B enter the approved pool. If the catalog omits parameter counts, the model stays in `needs_parameter_verification`. Size is never guessed from a model's name.

## Usage

```bash
python3 scripts/radar.py scan                        # scan the catalog, write the free-model report
python3 scripts/radar.py status                      # show the current report
python3 scripts/radar.py probe --model <model-id>    # probe one model (fail-closed resolution)
python3 scripts/radar.py sync --dry-run              # preview config sync (proposal only)
```

`probe` needs `OPENROUTER_API_KEY` in the environment. Never commit API keys or print key values.

## Scheduling (required)

This tool does not scan by itself. Free eligibility on OpenRouter changes without notice, so run a scan **every day** (cron / launchd / systemd timer):

```
0 8 * * * /usr/bin/python3 /path/to/scripts/radar.py scan
```

Compare each run against the previous report: newly listed free models, delisted models, repriced (no-longer-free) models, and changes to the eligible pool are what matter.

## Safety principles

- Never route to a paid model automatically. A 402, quota-exhausted response, or rate limit is not a reason to fall back to a paid provider.
- `sync` currently emits a proposal only; it does not rewrite agent configuration. Config changes should be reviewed, backed up, and applied atomically with a rollback path.

## Agent integration

Built for agent harnesses that delegate simple, repetitive, low-risk work to free models while keeping complex work on a primary model. See [SKILL.md](SKILL.md) for the host-side integration workflow (child agents, scheduling, model selection).

## Tests

```bash
python3 -m unittest discover -s tests
```

## License

MIT
