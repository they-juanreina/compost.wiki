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
| `compost create code` | Code with a definition and optional evidence, in a codebook frame | `--name`, `--definition`, `--evidence H-001,H-002`, `--codebook <name\|CB-id>` (default: primary) |
| `compost create theme` | Theme over a heterogeneous {code\|category} evidence set | `--name`, `--summary`, `--evidence code:C-…,category:CAT-…` (or `--codes`), `--codebook <ref>`, `--cross-lens` (spans ≥2 codebooks) |
| `compost endorse <artifact-ref>` | Promote an AI `[draft]` to researcher-approved | `--researcher`; ref = id, SHA prefix, or `latest:<kind>=<seed>` |
| `compost blame <ref>` | Print the three-actor lineage chain for an artifact | |
| `compost tag` | Suggest glossary terms from recurring noun phrases | `--apply` |
| `compost code` | Cluster highlights into suggested codes | `--apply`, `--threshold` (default 0.75) |
| `compost rescan` | Cross-session similarity scan → AI code drafts | |
| `compost recode` | Blind researcher re-coding (human-only, feeds agreement) | `--coder`, `--codebook <ref>` |
| `compost agreement` | Human↔machine intercoder agreement (Cohen's κ, Krippendorff's α) | `--min-units` (default 10), `--codebook <ref>` |
| `compost rerun <ref>` | Verify an AI generation's captured inputs; `--apply` regenerates and diffs | `--model` |
| `compost saturate` | Saturation analysis over the coded corpus | `--codebook <ref>` (frame-relative coverage) |

## Codebooks & categories

Codebooks are the **interpretive lenses** codes belong to (ADR 0001): two researchers can code one corpus under different stances and stay comparable. Categories are the **second-cycle / pattern-coding** tier (ADR 0002) grouping codes within one frame. Every code carries a `codebook_id`; the implicit `CB-primary` frame needs no setup. Codes are namespaced by frame on disk: `C-<codebook>/<code>` at `codebook/<codebook>/<code>.md` — a bare `C-<code>` still resolves as a shorthand.

| Command | What it does | Key flags |
|---|---|---|
| `compost codebook new <name>` | Create a codebook with a declared stance | `--stance inductive\|deductive\|in_vivo\|framework`, `--description` |
| `compost codebook list` | List the seed's codebooks (newest activity first) | |
| `compost codebook migrate` | Stamp pre-codebook codes with the primary frame | `--apply` (default dry-run) |
| `compost codebook migrate-ids` | Qualify legacy `C-<slug>` ids → `C-<codebook>/<slug>` + namespace files | `--apply` (refuses on a dirty git tree; `--force`) |
| `compost codebook duplicate <source> <new-name>` | Copy a codebook as a new independent lens (definitions + lineage travel; evidence re-grounds locally) | `--from <seed>` (reuse a validated frame from another study) |
| `compost codebook merge <from> <into>` | Fold one lens into another — re-home codes keep-distinct, reject-archive the source | `--apply` (default dry-run; refuses on a dirty git tree, `--force`) |
| `compost category new <name>` | Create a category (a codebook-internal grouping of codes) | `--definition`, `--codebook <ref>` |
| `compost category link <code> <category>` | Link a code to a category (one `is_primary` home per code) | `--primary` / `--no-primary` (axial) |
| `compost category unlink <code> <category>` | Remove a code↔category link (append-only archive) | |
| `compost category suggest` | AI-proposed categories via code-centroid clustering (land as `[draft]`) | `--threshold` (default 0.75) |
| `compost category list` | List categories and their member codes | |

## Export & maintenance

| Command | What it does | Key flags |
|---|---|---|
| `compost export [transcript-path]` | Export transcripts (`csv`, `md`, `eaf`) or the event log (`prov`, W3C PROV JSON-LD) | `--format`, `--out` |
| `compost validate seed\|transcript\|cues\|frames` | Validate artifacts against compost JSON schemas | |
| `compost reindex` | Rebuild derived state under `.compost/` | `--vectors` (also rebuilds the LanceDB index + backfills code_ids onto chunks) |
| `compost evals run\|harness` | Golden-set skill evals and the end-to-end harness suite | |

## Stubs (not implemented yet)

`compost serve` (the web UI surface), `compost query`, and `compost synthesize` — they print a stub notice pointing at their tracking issues.
