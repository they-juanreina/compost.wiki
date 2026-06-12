# Replication Study — Edges and Ecotones

A reproducible, advanced walkthrough: build **two interpretive lenses** over one interview and watch compost keep them — and their provenance — straight. Anyone, on any machine, can run this and get a *comparable* result. That's the point: it doubles as compost's cross-user / cross-machine / cross-team test protocol.

This builds on **[Your First Study](Your-First-Study)** (which gets you to an ingested seed). Here we add the codebook layer: declared standpoints, coding under more than one frame at once, and provenance that survives leaving the tool.

> **Requires** the codebook data model (compost ≥ the release that lands [ADR 0001](https://github.com/they-juanreina/compost/blob/main/docs/adr/0001-codebook-multiplicity.md) slice 1). Check with `compost codebook --help`.

## The corpus

**[Edges and Ecotones: Donna Haraway's Worlds at UCSC](https://escholarship.org/uc/item/9h09r84h)** — an oral-history interview with Donna Haraway by Irene Reti (UCSC Regional History Project, 2007). Public, open-access, and citable, so everyone studies the *same* text. (It's the same interview as Your First Study — here we read it through two theoretical frames instead of one.)

Download the **transcript PDF** from the eScholarship page above (the main "Download PDF" button).

## Preflight

```sh
compost models doctor          # Ollama up with an embeddings model (bge-m3)?
```

Embeddings are the only model this study needs — `search` is pure retrieval and no step here calls a chat/synthesis model.

## 1. Seed, with the question recorded

```sh
compost init edges-ecotones \
  --question "How does Donna Haraway narrate the standpoints, institutions, and intellectual worlds that shaped History of Consciousness at UC Santa Cruz?"
```

`--question` writes straight into `seed.md` — the seed states what it's for from the first commit.

## 2. Ingest

```sh
cp /path/to/edges-and-ecotones.pdf Seeds/edges-ecotones/sessions/_inbox/
compost watch --once --seed edges-ecotones
```

The PDF normalizes into one session (`S001`), one utterance per paragraph, embedded locally. *(Heads-up, recorded in the [findings](https://github.com/they-juanreina/compost/blob/main/docs/dogfood-edges-ecotones-findings.md): a text PDF isn't diarized — both speakers land under one speaker id, with "Reti:"/"Haraway:" inside the text.)*

```sh
compost search "feminist theory History of Consciousness" --seed edges-ecotones
```

You should get grounded passages back. Good — the corpus is queryable.

## 3. Two lenses, each declaring its standpoint

The move this study exists to exercise: **more than one valid reading of the same corpus, each naming where it stands.**

```sh
compost codebook new epistemology --stance framework \
  --description "Haraway's situated-knowledge lens: standpoint, partiality, accountability."
compost codebook new pluriversal-justice --stance framework \
  --description "Interdisciplinary worlds, collective production, designing-with."

compost codebook list --seed edges-ecotones
```

`list` shows both lenses plus the implicit `primary`. Every code you make next belongs to exactly one lens.

## 4. Code the same corpus under each lens

So that independent coders produce **comparable** codebooks, use these exact codes — but find your own evidence. Drive each highlight from a search hit (utterance ids depend on your PDF rendering, so don't copy mine — copy the *codes*):

```sh
# find a passage, note its session + utterance from the output, highlight it:
compost search "situated" --seed edges-ecotones
compost create highlight --session S001 --utterance <U-id> --span <a,b> \
  --text "<verbatim fragment>" --seed edges-ecotones
```

Then create these codes, citing the highlights you made (`--evidence H-001,…`):

**Lens `epistemology`** (`--codebook epistemology`)

| code | definition |
|---|---|
| `situated-standpoint` | Knowledge is partial and positioned; objectivity requires naming the knower's location, against the view from nowhere. |
| `disciplinary-edges` | Thinking across disciplinary boundaries as an epistemic stance, not a logistical fact. |

**Lens `pluriversal-justice`** (`--codebook pluriversal-justice`)

| code | definition |
|---|---|
| `interdisciplinary-worlds` | History of Consciousness as a world where many disciplines and ontologies coexist. |
| `collective-production` | Knowledge made cooperatively; credit the collective and the prior labor. |

```sh
compost create code --name situated-standpoint \
  --definition "Knowledge is partial and positioned; objectivity requires naming the knower's location." \
  --evidence H-001,H-002 --codebook epistemology --seed edges-ecotones
# …and so on for the other three.
```

Check the result:

```sh
compost codebook list --seed edges-ecotones      # two real lenses + implicit primary
grep codebook_id Seeds/edges-ecotones/codebook/*.md   # each code names its lens
```

## 5. The endorsement gate

Anything an agent or AI proposes lands as `[draft]` until a *different* human endorses it. Try it with an AI-authored draft:

```sh
COMPOST_USER=ai-suggester compost create code --name positioned-objectivity \
  --definition "Objectivity as positioned, not a view from nowhere." \
  --codebook epistemology --ai \
  --actor-id "agent:0.1.0:abc12345" --model "your-model" \
  --prompt-hash "$(python3 -c "print('a'*64)")" --seed edges-ecotones

compost blame C-positioned-objectivity --seed edges-ecotones   # one event: create / ai  →  [draft]

COMPOST_USER=you@example.com compost endorse C-positioned-objectivity --seed edges-ecotones
compost blame C-positioned-objectivity --seed edges-ecotones   # now: create/ai → endorse/researcher
```

A creator can't endorse their own draft — endorsement is a *second* actor accepting it. That's the trust gate, visible in `blame`.

## 6. Provenance that survives leaving the tool

```sh
compost export --format prov --seed edges-ecotones
```

This emits W3C **PROV-O** (with the PROV-AGENT vocabulary) for the whole event log — including your codebooks as `prov:Entity` and their creation as `prov:Activity`. The three-actor lineage is now externally verifiable and citable, not locked in compost.

## What should match — and what won't

Because this is a shared test, it helps to know what to expect:

**Identical across machines and users** — event actions, artifact shapes, `codebook_id` stamping, the `[draft] → endorsed` lineage, and the PROV-O structure. If yours differ, that's a bug worth filing.

**Expected to vary** — the embedding model's version changes retrieval ranking, so *which* passages you find (and thus your specific highlights) differ. The codes, definitions, and stances above are fixed precisely so the *codebooks* stay comparable even when the evidence each coder picks doesn't.

> **Coming next:** once `--codebook` scoping lands on `compost recode` / `compost agreement`, two people independently following this page — coding the *same* shared lens — is a real inter-rater reliability test (Cohen's κ / Krippendorff's α within a frame). That's the cross-team validation this walkthrough is built toward.

## Notes

- Run from a working directory **outside** any unrelated `Seeds/` tree (e.g. `~/compost-seeds/`), never your home folder.
- The full seam log from the reference run lives in the repo: [docs/dogfood-edges-ecotones-findings.md](https://github.com/they-juanreina/compost/blob/main/docs/dogfood-edges-ecotones-findings.md).
