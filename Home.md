# compost

**Local-first, AI-ready research analysis harness for coding agents and humans.**

Drop interview recordings and legacy research files (PDF, DOCX, PPTX, CSV, XLSX, TXT) into a *seed*. Compost transcribes audio with descriptive cues — typed silences, laughter, sighs, prosody — diarized by speaker, and normalizes legacy documents into the same shape. Everything is embedded locally and made searchable. A coding agent (Claude Code) reasons over the corpus through typed tools; every highlight, code, and theme it suggests carries three-actor provenance and stays a `[draft]` until a researcher endorses it.

Runs on your machine. **No API key required** — the filesystem is canonical, embeddings run on local Ollama, and the reasoning is done by whatever agent drives the tools.

## Why compost?

- **Local-first.** Your interviews never leave your machine. After one-time model downloads, everything runs offline.
- **Provenance you can trust.** Every change is an append-only event with a three-actor model: **researcher** (human, accountable), **agent** (deterministic software), **AI-suggestion** (untrusted until endorsed). `compost blame` prints the lineage of any artifact.
- **Agent-native.** Every operation is a CLI verb that emits JSON. The same engine is exposed as Claude Code slash commands and MCP tools.
- **Grounded answers.** `compost chat` answers only from retrieved passages, validates every citation verbatim, and says *insufficient evidence* rather than inventing.

## Get started

| Page | What's there |
|---|---|
| [Your First Study](Your-First-Study) | **Start here if you're new to the terminal** — a 30-minute walkthrough ingesting a real (CC-licensed) Donna Haraway interview |
| [Installation and Setup](Installation-and-Setup) | Installing the CLI, the guided `compost setup`, the Claude Code / Cowork plugin |
| [Usage Guide](Usage-Guide) | The full workflow with worked examples: seed → ingest → transcribe → search → highlight → code → theme → endorse → export |
| [Replication Study — Edges and Ecotones](Replication-Study-Edges-and-Ecotones) | An advanced, **reproducible** study: two interpretive lenses over one Haraway interview — and compost's cross-team test protocol |
| [CLI Reference](CLI-Reference) | Every command at a glance |
| [FAQ and Troubleshooting](FAQ-and-Troubleshooting) | Common errors and how to fix them |
| [Contributing](Contributing) | Dev setup, tests, code style, how to file issues |

## 60-second taste

No recordings needed — explore the bundled sample corpus:

```sh
compost init sample --from-sample
compost status --seed sample --human
compost search "confiar" --seed sample
compost chat "¿por qué desconfían de las alertas?" --seed sample --human
```

## Status

**v0.2.1** completes the **codebook & category data model**: `compost codebook duplicate` (copy a lens as a new independent frame; cross-study reuse via `--from`) and `merge` (fold one lens into another, keep-distinct) now ship on the qualified-code-id foundation. v0.2.0 introduced the model on top of the v0.1 harness: codes belong to declared interpretive lenses (codebooks), group into second-cycle categories, and ground themes through a heterogeneous {code|category} evidence set — with codebook-scoped agreement/saturation and codebook-filtered retrieval. The v0.1 base is feature-complete: ingest, native + Docker transcription, legacy document ingest, local embeddings (Ollama + LanceDB), hybrid retrieval (BM25 + dense vectors via RRF), grounded chat with enforced citations, three-actor provenance, the Claude Code plugin, and the `compost setup` doctor. The web UI (transcript player, drag-to-highlight, theme board) is the next milestone.

See the [ROADMAP](https://github.com/they-juanreina/compost/blob/main/ROADMAP.md) for the full design and milestone breakdown. Licensed under [MIT](https://github.com/they-juanreina/compost/blob/main/LICENSE).
