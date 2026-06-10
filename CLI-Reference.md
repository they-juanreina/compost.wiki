# CLI Reference

Every command at a glance. Output is **JSON when piped or called by an agent** and human-readable at a TTY; force either with `--json` or `--human`. `compost <command> --help` documents every flag.

Most commands take `--seed <name>`; with a single seed under `./Seeds` it can be omitted.

**Exit codes:** `0` ok · `1` error · `2` transcriber down / model missing (`transcribe`) · `3` insufficient evidence (`chat`).

## Setup & seeds

| Command | What it does | Key flags |
|---|---|---|
| `compost setup` | Doctor — checks every prerequisite and prints a fix-it checklist | `--provision-native` (build the Apple Silicon ASR venv), `--json` |
| `compost init <seed-name>` | Scaffold `Seeds/<name>/` plus `.compost/` and config.toml | `--force`, `--from-sample` |
| `compost migrate <path>` | Rename a legacy `01_*/02_*` seed in place and scaffold `.compost/` | `--apply` (default is dry-run) |
| `compost config get\|set\|show` | Read/write dotted keys in `.compost/config.toml` | `set … --type=bool\|int` for non-strings |
| `compost models doctor` | Probe configured LLM/embedding providers, report health per task | |

## Ingest & transcription

| Command | What it does | Key flags |
|---|---|---|
| `compost watch` | Run the filesystem watcher + harness loops (ingest → transcribe → embed) | `--once` (drain and exit), `--interval-ms` |
| `compost jobs` | List the ingest job queue (status, attempts, last error) | `--status`, `--seed` |
| `compost jobs requeue` | Reset permanently-failed jobs for a fresh round of attempts | `--id`, `--seed` |
| `compost ingest <path>` | Queue a file or folder for ingestion | |
| `compost import <file>` | Import an existing text transcript | `--session`, `--language` |
| `compost transcribe <session-id>` | Transcribe one session directly | `--engine parakeet\|whisper`, `--model`, `--language`, `--runtime`, `--base-url` |
| `compost label <session-id>` | Assign speaker roles to diarized clusters | `--type clusterId=moderator\|participant\|other` |
| `compost snap <session-id>` | Capture a frame from a session video at a timestamp | |

## Retrieval & reading

| Command | What it does | Key flags |
|---|---|---|
| `compost search <query>` | Grounded passage retrieval (hybrid BM25 + dense, no LLM) | `--top-k` (default 8) |
| `compost chat <question>` | RAG-grounded chat — answers carry validated citations or "insufficient evidence" | `--chat-id` |
| `compost session <session-id>` | Print a session transcript + frame index as JSON | |
| `compost status` | Seed overview: sessions, transcription state, index, warnings | |

## Authoring & provenance

| Command | What it does | Key flags |
|---|---|---|
| `compost create highlight` | Highlight anchored to an utterance span | `--session`, `--utterance`, `--span start,end`, `--text`; `--ai --actor-id --model` for AI authorship |
| `compost create code` | Code with a definition and optional evidence | `--name`, `--definition`, `--evidence H-001,H-002` |
| `compost create theme` | Theme grouping codes under a summary | `--name`, `--summary`, `--codes` |
| `compost endorse <artifact-ref>` | Promote an AI `[draft]` to researcher-approved | `--researcher`; ref = id, SHA prefix, or `latest:<kind>=<seed>` |
| `compost blame <ref>` | Print the three-actor lineage chain for an artifact | |
| `compost tag` | Suggest glossary terms from recurring noun phrases | `--apply` |
| `compost code` | Cluster highlights into suggested codes | `--apply`, `--threshold` (default 0.75) |
| `compost rescan` | Cross-session similarity scan → AI code drafts | |
| `compost recode` | Blind researcher re-coding (human-only, feeds agreement) | `--coder` |
| `compost agreement` | Human↔machine intercoder agreement (Cohen's κ, Krippendorff's α) | `--min-units` (default 10) |
| `compost rerun <ref>` | Verify an AI generation's captured inputs; `--apply` regenerates and diffs | `--model` |
| `compost saturate` | Saturation analysis over the coded corpus | |

## Export & maintenance

| Command | What it does | Key flags |
|---|---|---|
| `compost export [transcript-path]` | Export transcripts (`csv`, `md`, `eaf`) or the event log (`prov`, W3C PROV JSON-LD) | `--format`, `--out` |
| `compost validate seed\|transcript\|cues\|frames` | Validate artifacts against compost JSON schemas | |
| `compost reindex` | Rebuild derived state under `.compost/` | `--vectors` (recognized but not wired yet) |
| `compost evals run\|harness` | Golden-set skill evals and the end-to-end harness suite | |

## Stubs (not implemented yet)

`compost serve` (web UI, v0.2), `compost query`, `compost synthesize` — they print a stub notice pointing at their tracking issues.
