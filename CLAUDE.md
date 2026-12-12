# Χ-Bench

Use locked `uv` and `uv run pytest`. For behavior changes see [architecture](docs/architecture.md), [CLI](docs/cli.md), [judging](docs/judge.md) and [reproduction](docs/reproduce.md). Keep legacy `actava-bench/` separate. Use a clean `codex/` branch, hooks and signing for routine PRs. Fix failing checks. Never bypass hooks or commit signing.

## Benchmark integrity

- Preserve published paths and checksums. Alias image paths. Limit expectations, scoring and fixtures to judges. Keep each task's artifact and MCP access scoped.
- Match the dataset pin to the submission YAML and validate changed submissions with `cb`. Record revision, image, harness, model, vendor and gateway, command, coverage and deviations from the pinned judge protocol.
- Aggregate in order within each root before combining disjoint rows. Record cost coverage and leave missing usage unknown. Verify concurrency with correlated traces or server times.

## Runs

Keep agent routing separate from judge credentials. Preserve Tinker replay, Nemotron and Sonnet 5 patient and P2P simulator contracts, including empty overrides. Verify the actual harness CLI version inside the runtime image against the required pin. Rebuild stale layers before testing a new model. Allow adaptive tool choice and verify calls in traces.

Scope live judges, provider calls, paid trials and slow Docker checks explicitly. Let `cb` parse dotenv. Keep data and secrets local. Use redacted Harbor logs and artifacts, starting with trial streams for failures. Process arguments may expose credentials.

For Cup communications verify organizer dates, routes and rules. Distinguish deadline, private evaluation, results and IEEE camera-ready report. Write ASD-STE100 FAQs with contacts and link essential sources in announcements.
