# Contributing

Contributions are welcome — bug reports, docs fixes, and code.

## Dev setup

```sh
git clone https://github.com/they-juanreina/compost.git
cd compost
pnpm install
pnpm build
```

Requirements: **Node 22+** (see `.nvmrc`) and **pnpm 10+**. The repo is a pnpm workspace:

| Package | What it is |
|---|---|
| `cli/` | The Node core — every verb lives in `cli/src/commands/` |
| `plugin/` | Claude Code / Cowork packaging: slash commands, skills, MCP server |
| `transcriber/` | Python ASR pipeline (Parakeet/Whisper + pyannote) + Docker fallback |
| `retrieval/` | Hybrid retrieval (BM25 + dense + RRF, rerank stage) |
| `provenance/` | Three-actor event log |
| `schema/` | JSON schemas for transcripts, cues, frames |
| `evals/` | Golden-set and harness eval suites |
| `web/` | Web UI (upcoming milestone) |

## Workflow

```sh
pnpm lint        # biome check .
pnpm lint:fix    # auto-fix
pnpm format      # biome format --write .
pnpm typecheck   # all packages
pnpm test        # all packages
pnpm build       # all packages
```

Code style is enforced by [Biome](https://biomejs.dev) (`biome.json` at the root) plus `.editorconfig`. CI (`.github/workflows/ci.yml`) runs lint, typecheck, and tests on every PR; an ASR smoke workflow covers the transcriber.

## Making changes

1. Fork and create a feature branch.
2. Keep changes focused; add or update tests next to the code (`*.test.ts`, run with `pnpm test`).
3. Update docs (`docs/`, command `--help` text) when behavior changes.
4. Open a PR — the [PR template](https://github.com/they-juanreina/compost/blob/main/.github/PULL_REQUEST_TEMPLATE.md) will guide you.

## Issues

Use the issue templates:

- **Bug** — include `compost setup --json` output and, for artifact problems, the relevant `compost blame` lineage.
- **Feature** — check the [ROADMAP](https://github.com/they-juanreina/compost/blob/main/ROADMAP.md) and existing milestones first.
- **Decision** — for design discussions; accepted decisions are numbered and referenced from code and docs.

## Design context

Before larger contributions, skim:

- [ROADMAP.md](https://github.com/they-juanreina/compost/blob/main/ROADMAP.md) — full design + milestone breakdown
- [docs/host-llm-routing.md](https://github.com/they-juanreina/compost/blob/main/docs/host-llm-routing.md) — why the agent reasons and compost does retrieval + storage + provenance
- [docs/provenance-deepening-design.md](https://github.com/they-juanreina/compost/blob/main/docs/provenance-deepening-design.md) — the reproducibility + agreement layer
- [SECURITY.md](https://github.com/they-juanreina/compost/blob/main/SECURITY.md) — reporting vulnerabilities

## License

MIT. By contributing you agree your contributions are licensed under the same terms.
