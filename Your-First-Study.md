# Your First Study — a guided walkthrough

A hands-on introduction for researchers, designers, POs, and PMs. In about 30 minutes you'll ingest a real interview — first its PDF transcript, then the audio recording — and put questions to it with compost.

The example is real research material: ***Edges and Ecotones: Donna Haraway's Worlds at UCSC*** (2007), an oral history interview with Donna Haraway conducted by Irene Reti for UC Santa Cruz's Regional History Project, published under a [Creative Commons Attribution license](https://creativecommons.org/licenses/by/3.0/). Haraway, citing her interest in aurality, had the audio published alongside the transcript — which makes it a fitting test corpus for a tool built around interview recordings.

## Terminal conventions on this page

On a Mac, open **Terminal** (`⌘ + Space`, type "Terminal", Enter). Each code block below is a command: paste it at the prompt and press Enter. Commands operate relative to your current folder; `cd <folder>` changes it, the way opening a folder does in Finder.

Compost speaks JSON (a machine-readable format) when piped or driven by an AI agent, and readable output at a terminal. If a command ever shows you JSON and you'd rather not read it, append `--human`.

## 1. Set up compost — once

```sh
npm install -g @they-juanreina/compost-cli
compost setup
```

`compost setup` is a short guided interview: it checks each prerequisite and offers to fix what's missing — you confirm each step before it runs. Two of its questions deserve a moment's thought:

- **HuggingFace token.** Audio transcription labels who is speaking, which requires a free HuggingFace account, a token, and accepting two model licenses (the wizard gives you the exact links). If you'd rather get going with just the PDF, press Enter to skip — you can rerun `compost setup` when you reach step 7.
- **Chat model.** `compost chat` answers questions from your transcripts. Local (a ~5 GB one-time download, then fully offline) or cloud (an Anthropic API key, better synthesis quality) — your call. Either way the wizard configures it so chat just works later.

Details of what gets installed and where: [Installation and Setup](Installation-and-Setup).

## 2. Make a home for your research

```sh
mkdir -p ~/Research
cd ~/Research
```

Compost keeps studies in a `Seeds/` folder it creates *inside your current folder*. So run compost commands from `~/Research` itself — not from inside a folder already named `Seeds`, which would nest a second `Seeds/Seeds/` level (compost warns if you do).

## 3. Create a seed

A **seed** is one study — a directory holding everything that belongs to it: recordings, transcripts, highlights, codes, themes. Create one:

```sh
compost init haraway-study
```

This scaffolds `Research/Seeds/haraway-study/` with subfolders for `sessions`, `highlights`, `codebook`, `glossary`, and more. Everything compost produces is ordinary files in this tree — the filesystem is the canonical store, browsable in Finder, nothing locked away in an opaque database.

## 4. Download the interview

The interview lives on eScholarship, UC's open-access repository:

**<https://escholarship.org/uc/item/9h09r84h>**

Download two files:

1. **The transcript PDF** — the main "Download PDF" button (106 pages).
2. **The interview audio (MP3)** — under **"Supporting Material"** on the same page.

## 5. Ingest the PDF

Every seed has an **inbox** — the folder you drop research material into. Open it in Finder:

```sh
open Seeds/haraway-study/sessions/_inbox
```

Drag the PDF in — just the PDF for now; the audio gets its own session in step 7. Then process the inbox:

```sh
compost watch --once
```

One pass does the whole chain: the file becomes a **session** (`S001`), its text is extracted into a transcript, and the transcript is embedded for search. Check the result:

```sh
compost status
```

```
  haraway-study  [planning]
    sessions:   1 (1 transcribed, 0 queued, 0 in _inbox)
```

Inside `sessions/S001/` you'll find the original file, `transcript.json` (the machine-readable transcript), and `transcript.md` — a readable rendering you can open anywhere.

> **If `watch` reports failures:** it tells you which jobs failed and why — almost always the ingest engine isn't set up, which `compost setup` fixes. A failed job retries on the next pass, up to three attempts; after that, `compost jobs` shows what's stuck and `compost jobs requeue` gives everything a fresh start once the cause is fixed.

## 6. Ask the interview questions

Search returns ranked verbatim passages — no AI in the loop, every result a real quote with its position:

```sh
compost search "history of consciousness"
compost search "feminist theory at UCSC"
```

With Ollama running (the wizard set this up), results report `retrieval: "hybrid"` — keyword and semantic search fused. Without it, compost degrades to keyword-only rather than failing.

For question-answering over the corpus:

```sh
compost chat "why did Haraway want the audio of her interviews published?"
```

`compost chat` answers only from retrieved passages and validates every citation verbatim against the transcript. When the corpus doesn't support an answer, it says *insufficient evidence* rather than speculating. It uses the model you chose during setup; `compost models doctor` shows the current routing if you're curious or want to change it.

## 7. Transcribe the audio

The audio pipeline produces a diarized transcript — speaker turns, typed silences, sighs, laughter, prosody cues. It needs the HuggingFace token from step 1; if you skipped it then, rerun `compost setup` now (it only asks for what's still missing).

Drag the MP3 into the same inbox, then:

```sh
compost watch --once
```

The recording becomes session `S002`. On Apple Silicon transcription runs at roughly 16× realtime, so this two-hour recording takes under ten minutes — `compost status` shows progress. When it's done, read it:

```sh
compost export Seeds/haraway-study/sessions/S002/transcript.json --format md --human
```

Speaker turns appear as `SPEAKER_00`, `SPEAKER_01` with audio cues inline — the descriptive transcript that search, highlights, and themes build on. Searches now draw on both the PDF and the audio.

## 8. Where to go next

- Create your first **highlight**, **code**, and **theme** — [Usage Guide](Usage-Guide) sections 6–7. AI-suggested artifacts stay marked `[draft]` until you approve them with `compost endorse`.
- Hand the analysis to an agent: with the [Claude Code plugin](Installation-and-Setup#4-install-the-plugin-optional-for-claude-code--cowork) installed, an agent can search, read sessions, and propose codes and themes — every suggestion carries provenance and waits for your endorsement.
- Start your own study: `compost init my-study`, drop your material in its inbox, and repeat from step 5.

## If something goes wrong

`compost setup` diagnoses most problems and offers the fix — rerun it first. `compost jobs` shows the state of every ingest job and why anything failed. Beyond that: [FAQ and Troubleshooting](FAQ-and-Troubleshooting).

---

*Example material: "Edges and Ecotones: Donna Haraway's Worlds at UCSC" by Donna Haraway and Irene Reti (Regional History Project, UCSC Library, 2007), used under [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/).*
