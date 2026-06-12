# Usage Guide

The full researcher workflow with worked examples: **seed → ingest → transcribe → search → highlight → code → theme → endorse → export**. Every command emits JSON by default (agents parse it); add `--human` for pretty terminal output.

All examples assume the CLI is installed — see [Installation and Setup](Installation-and-Setup).

## The mental model

- A **seed** is one study: a directory under `Seeds/<name>/` holding sessions, highlights, a codebook, themes, a glossary, and exports. The filesystem is canonical — everything is files you can read and version.
- `.compost/` holds derived state (config, SQLite event log, search index). You can rebuild it with `compost reindex`.
- **Three actors** touch a seed: a *researcher* (human, accountable), an *agent* (deterministic software), and *AI-suggestions* (model output, untrusted). AI-authored artifacts stay `[draft]` until a researcher endorses them.

## 1. Create a seed

```sh
compost init data-hub
```

This scaffolds `Seeds/data-hub/` (plan, sessions, glossary, highlights, codebook, synthesis, exports, legacy) and `.compost/` (config.toml, AGENTS.md, the SQLite stores). Open `.compost/config.toml` to adjust providers and the frame profile.

Useful flags: `--force` overwrites an existing seed; `--from-sample` unpacks the bundled sample corpus instead of an empty tree.

> **Tip:** with a single seed under `./Seeds`, you can omit `--seed` everywhere — compost resolves it automatically.

## 2. Ingest material

Drop recordings (audio/video) and legacy artifacts (PDF, DOCX, PPTX, CSV, XLSX, TXT) into the seed's inbox, then run the pipeline:

```sh
cp ~/interviews/*.m4a ~/old-research/*.docx Seeds/data-hub/sessions/_inbox/
compost watch --once --seed data-hub      # drain the queues once and exit
```

`compost watch` (without `--once`) keeps running as a filesystem watcher — drop files in, they get processed. The ingest-watcher assigns session ids (`S001`, `S002`, …) and moves files to `sessions/<sid>/source.<ext>`; the transcribe-worker produces `transcript.json` (typed silences, audio cues, prosody, frames) and a `transcript.md` mirror; the embed step builds the local search index.

Check progress at any time:

```sh
compost status --seed data-hub --human
```

### Transcribing a single session directly

```sh
compost transcribe S001 --seed data-hub
# → runtime: native, engine: parakeet     (auto-selected on Apple Silicon)
```

Tune with `--engine parakeet|whisper` (Whisper covers ~99 languages vs Parakeet's 25), `--model <id>`, `--language <tag>`, or `--runtime docker` to force the container. See [docs/transcription.md](https://github.com/they-juanreina/compost/blob/main/docs/transcription.md) for details.

## 3. Search the corpus

Grounded passage retrieval — no LLM involved:

```sh
compost search "what makes people distrust an alert" --seed data-hub --top-k 8
```

Retrieval is hybrid when the LanceDB index and an embeddings provider are present (BM25 + dense vectors fused via Reciprocal Rank Fusion, reported as `retrieval: "hybrid"`), and falls back cleanly to BM25 otherwise.

## 4. Ask the corpus a question

```sh
compost chat "why do users override the alert?" --seed data-hub --human
```

`compost chat` answers **only** from retrieved passages and validates every citation (the utterance must be in the retrieval set; the quote must match verbatim) before returning. If the corpus doesn't support an answer, it says *insufficient evidence* (exit code 3) instead of guessing.

## 5. Read a session

```sh
# JSON transcript + frame index (agent-friendly)
compost session S001 --seed data-hub

# human-readable markdown render of the rich transcript
compost export Seeds/data-hub/sessions/S001/transcript.json --format md --human
```

## 6. Highlight, code, theme

Create artifacts by hand (researcher-authored):

```sh
# a highlight anchored to a span of an utterance
compost create highlight --session S001 --utterance U-0002 \
  --span 0,16 --text "no confío en eso" --seed data-hub

# a code with a definition and evidence
compost create code --name distrust-of-automation \
  --definition "Participant doubts automated alerts and prefers manual checks" \
  --evidence H-001,H-002 --seed data-hub

# a theme grouping codes
compost create theme --name control-earns-trust \
  --summary "Trust grows when users retain a manual override" \
  --codes C-distrust-of-automation,C-manual-override --seed data-hub
```

Or let the machine propose:

```sh
compost tag --seed data-hub            # suggest glossary terms (add --apply to write them)
compost code --seed data-hub --apply   # cluster highlights into AI [draft] codes
compost rescan --seed data-hub         # cross-session similarity scan → AI code drafts
```

AI/agent-authored artifacts carry `--ai` provenance and surface as `[draft]`.

## 7. Codebooks & categories

A **codebook** is the interpretive lens a code belongs to — its declared stance (inductive, deductive, in-vivo, framework). Two researchers can code one corpus under different lenses and stay comparable; agreement and saturation are measured *per frame*. Every code lives in a codebook (the implicit `CB-primary` if you don't say otherwise), and is namespaced by it on disk: `C-<codebook>/<code>` at `codebook/<codebook>/<code>.md`. A bare `C-<code>` still works everywhere as a shorthand.

```sh
# declare a lens, then code into it
compost codebook new epistemology --stance framework --seed data-hub
compost create code --name situated-knowledge --definition "standpoint shapes the claim" \
  --codebook epistemology --evidence H-003 --seed data-hub
# → id C-epistemology/situated-knowledge

# scope analysis to one frame
compost saturate --codebook epistemology --seed data-hub
compost agreement --codebook epistemology --seed data-hub
```

**Categories** are the second-cycle / pattern-coding tier: a codebook-internal grouping of codes (with a definition), each code having one `is_primary` home plus optional axial links.

```sh
compost category new agency --definition "who gets to act" --codebook epistemology --seed data-hub
compost category link C-situated-knowledge agency --seed data-hub
compost category suggest --seed data-hub        # AI-proposed categories (code-centroid clustering) → [draft]
```

**Themes** rest on a heterogeneous evidence set — codes, categories, or both — and may span lenses:

```sh
compost create theme --name knowing-as-acting \
  --summary "Situated knowledge and agency co-constitute the claim" \
  --evidence code:C-epistemology/situated-knowledge,category:CAT-agency --seed data-hub

# a cross-lens theme must cite evidence from ≥2 codebooks
compost create theme --name bridge --summary "…" --cross-lens \
  --evidence code:C-epistemology/situated,code:C-primary/distrust --seed data-hub
```

Existing pre-codebook seeds keep working unchanged; to adopt the namespaced id form on disk, run `compost codebook migrate-ids` (dry-run first) and then `compost reindex --vectors`.

## 8. Endorse and trace

Nothing AI-authored is promoted into exports until a researcher endorses it:

```sh
# who created what — the full three-actor lineage chain
compost blame latest:highlight=data-hub --seed data-hub --human

# promote a draft to researcher-approved
compost endorse C-distrust-of-automation --seed data-hub
```

`endorse` accepts an artifact id (`H-NNN` / `C-slug` / `T-slug`), a SHA256 prefix, or a `latest:<kind>=<seed>` ref. A second endorse by the same researcher is a no-op.

## 9. Export

```sh
compost export Seeds/data-hub/sessions/S001/transcript.json --format csv --out out.csv
compost export Seeds/data-hub/sessions/S001/transcript.json --format eaf --out out.eaf   # ELAN
compost export --format prov --seed data-hub                                             # W3C PROV JSON-LD
```

Un-endorsed AI content is marked `[draft]` in reports.

## Driving compost from an agent

Three surfaces, one engine:

1. **Bash (any coding agent)** — every operation is a `compost` subcommand emitting JSON. Exit codes are meaningful: `0` ok, `1` error, `2` transcriber down/model missing, `3` insufficient evidence.
2. **Claude Code plugin** — slash commands plus skills (querying-research-knowledge, thematic-coding, journey-mapping, saturation-analysis).
3. **MCP server** — typed tools wrapping the CLI (`compost_status`, `compost_blame`, `compost_export` read-only; `compost_ingest`, `compost_transcribe` as mutations). Point any MCP client at `node plugin/dist/mcp/server.js`.

See the [agent integration tutorial](https://github.com/they-juanreina/compost/blob/main/docs/tutorials/agent-integration.md).

## What's not here yet

- `compost serve` (web UI), `query`, and `synthesize` are stubs — the web UI is the next milestone.
- `compost codebook merge | fork | import` are stubs; the qualified-id foundation they build on shipped in v0.2.0 (tracked in #269).
- The cross-encoder rerank stage is implemented and tested but has no CLI caller yet; `search`/`chat` return RRF-fused results directly.

Next: the [CLI Reference](CLI-Reference) for every command, or [FAQ and Troubleshooting](FAQ-and-Troubleshooting) if something misbehaves.
