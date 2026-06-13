# Installation and Setup

Compost runs entirely on your machine. Nothing you ingest leaves it — embeddings, search, transcription, and provenance are all local. The only network use is downloading the tools and models themselves, plus the optional cloud chat upgrade if you choose it.

Two commands do the whole job:

```sh
npm install -g @they-juanreina/compost-cli
compost setup
```

The rest of this page explains what those two commands need and what they set up, so you know what's on your machine and why.

## 1. Install the CLI

Compost is a command-line tool distributed through npm, which ships with [Node.js](https://nodejs.org) (version 22 or newer). If `node --version` prints an error, install Node first — the macOS installer from nodejs.org is fine, no terminal knowledge needed.

Then:

```sh
npm install -g @they-juanreina/compost-cli
```

`compost --version` confirms it worked.

**Keeping it current:** the same command with `@latest` updates it. An out-of-date install is worth ruling out early when something misbehaves — old versions miss bundled components that newer ones ship.

```sh
npm install -g @they-juanreina/compost-cli@latest
```

## 2. Run the guided setup

```sh
compost setup
```

At a terminal this is a short interview, not a checklist to transcribe by hand. It checks each prerequisite and, for anything missing, shows the exact fix and runs it once you confirm — nothing installs without your yes. It covers:

- **Ollama** — the local model runtime behind search embeddings (and local chat). Installed and started for you on macOS if you confirm; one download link otherwise.
- **The embedding model** (`bge-m3`, ~1.2 GB) — pulled on confirmation.
- **The ingest engine** — transcribes audio *and* extracts text from PDFs and documents. On Apple Silicon this runs natively (fast, no container); on other platforms setup starts the Docker fallback. Either way it's one confirmed step.
- **Your HuggingFace token** — needed only for audio, where compost labels who is speaking (diarization). The wizard shows where to create the free token and which two model licenses to accept, takes the token with hidden input, stores it in your OS keychain (never in a project file), and verifies both licenses on the spot. Press Enter to skip it until you have audio to transcribe.
- **How `compost chat` should run** — your choice: a local model (~5 GB download, fully offline, no account) or an Anthropic API key (better synthesis quality; sends transcript excerpts to the API; stored in the keychain). Your answer is saved machine-wide, so every study you create starts with working model routing. Skippable.

Rerun `compost setup` any time — it only proposes what's still missing, so it's also the recovery tool when something breaks later.

For scripts, agents, and CI the same command is a read-only JSON diagnostic: pipe it, pass `--json`, or pass `--check`. Nothing is installed or prompted on those paths.

## 3. Where things live

Setup writes to exactly three places, all outside your research data:

| What | Where | Why there |
|---|---|---|
| Transcription engine (Python venv) | `~/.compost/transcriber-venv` | Heavy, machine-specific; shared by all studies |
| Tokens and API keys | OS keychain (file fallback is `0600 ~/.compost/secrets.env`) | Never inside a study folder, so studies are safe to share |
| Your setup answers (model routing) | `~/.compost/config.toml` | Applied to each new study's config at `compost init` |

Your studies themselves live wherever you create them — a `Seeds/` folder inside your chosen research directory, as ordinary files you can browse in Finder. See [Your First Study](Your-First-Study).

## 4. Install the plugin (optional, for Claude Code / Cowork)

The plugin gives you slash commands (`/compost-setup`, `/compost-ingest`, `/compost-status`, `/compost-chat`, `/compost-tag`, `/compost-blame`, `/compost-codebook`) plus skills (thematic-coding, pattern-coding, codebook-lenses, intercoder-agreement, saturation-analysis, journey-mapping, querying-research-knowledge) and MCP tools so an agent can drive compost. It does **not** bundle the CLI, so steps 1–2 come first.

- **Claude Code:** `claude plugins add compost`
- **Cowork:** install from the Cowork registry

The MCP server finds the CLI via `compost` on PATH, or via a `COMPOST_CLI` env var pointing at the installed `dist/index.js`.

## 5. For contributors: building from source

```sh
git clone https://github.com/they-juanreina/compost.git
cd compost && pnpm install && pnpm build
```

This produces `cli/bin/compost.js`; link it with `pnpm --filter compost-cli link --global`. See [Contributing](Contributing) for the test and lint workflow.

## Offline note

After setup's one-time downloads, compost runs fully offline — embeddings, retrieval, transcription, document ingest, and provenance are all local. The cloud chat option is the single exception, and it's opt-in.

## If setup reports a problem it can't fix

The wizard names the gap and the manual fix for anything it can't do itself (for example, accepting the pyannote licenses has to happen in your browser, logged into your HuggingFace account). The [FAQ and Troubleshooting](FAQ-and-Troubleshooting) page covers the recurring cases, and `compost setup --check --human` prints the current state of every check at any time.
