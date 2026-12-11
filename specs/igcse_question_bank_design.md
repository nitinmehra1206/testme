---
title: IGCSE Topic-wise Question Bank Generator
description: Design for ingesting a directory of IGCSE question papers (Physics, Chemistry, Maths, Biology) and producing subject-wise, topic-wise question banks with their diagrams and tables kept.
published: false
date: 2026-12-11T00:00:00.000Z
tags: igcse, question-bank, pdf-extraction, classification, design
editor: markdown
dateCreated: 2026-12-11T00:00:00.000Z
---

# IGCSE Topic-wise Question Bank Generator

## Authors

- TBD

## Introduction

Teachers and students preparing for IGCSE exams want to practise **one topic at a time** (e.g. "Physics → Electricity → Series and parallel circuits"). Past papers mix topics, so this is hard. This system reads a directory of IGCSE past question papers for **Physics, Chemistry, Maths and Biology** and does four things:

1. Splits each paper into individual questions. Every question keeps its stem, sub-parts, answer options and marks, plus any **diagrams or tables** it refers to.
2. Classifies each question against the subject's syllabus topic list.
3. Stores the questions in one queryable **question bank per subject**, organised by topic.
4. Exports printable / shareable topic-wise question banks (Markdown, PDF, JSON).

The system handles the two main paper styles:

- **Multiple-choice (MCQ) papers:** a numbered stem, often referring to a diagram or table, followed by options **A–D**. The options can be text, numbers or images.
- **Theory / structured papers:** a numbered question with lettered and roman-numeral sub-parts (`1 (a) (i)`). Diagrams and tables (`Fig. 2.1`, `Table 3.1`) appear inside the question and are shared by its sub-parts. Each part carries marks (`[2]`) and the question ends with a total (`[Total: 8]`).

## Requirements

### Functional

| ID | Requirement |
|----|-------------|
| F1 | Take an **input directory** (searched recursively) of question-paper PDFs. Papers are identified by file name and/or cover-page content. |
| F2 | Find each paper's **subject** (Physics, Chemistry, Maths, Biology), **session/year**, **paper number/variant** and **paper type** (MCQ vs theory). Use the Cambridge file-name convention when it's there (e.g. `0625_s23_qp_42.pdf` → Physics, May/June 2023, Paper 4, variant 2) and fall back to reading the cover page. |
| F3 | Skip non-question-paper files (mark schemes `ms`, examiner reports `er`, grade thresholds `gt`) and log them. Record **inserts** (`in`) and attach them to their paper, because figures/data for some questions may live there. |
| F4 | Split each paper into **questions**, keeping their hierarchy (question → part → sub-part), marks per part, and total marks. |
| F5 | For MCQ questions, pull out the stem and **all options A–D**. An option can be text or an **image** (e.g. four circuit diagrams or four graphs). Store image options as assets. |
| F6 | Find every **diagram, graph, photo and table** a question refers to (by caption such as "Fig. 1.2" / "Table 4.1", or by being placed inside the question's region). Crop each as an image asset at print quality (≥ 200 DPI). Also transcribe **tables** into structured form (Markdown/JSON). |
| F7 | Questions that **span pages** (stem on one page, a figure or later parts on the next) must come out as one question. |
| F8 | Remove exam furniture: answer lines, dotted lines, blank working space, "DO NOT WRITE IN THIS MARGIN", page headers/footers, barcodes, and "Turn over" / "BLANK PAGE" markers. |
| F9 | Classify each question into the subject's **topic taxonomy** (topic → sub-topic). Give a primary topic, optional secondary topics, and a confidence score. Theory questions also get **per-part** topic tags, since sub-parts often cover different topics. |
| F10 | Keep a **topic taxonomy per subject** in an editable config file (seeded from the syllabus). A taxonomy change can trigger re-classification without re-extracting anything. |
| F11 | Detect **duplicate / near-duplicate questions** (the same question re-used across variants or sessions) and group them, keeping one canonical copy that lists all its sources. |
| F12 | Send low-confidence extractions and classifications to a **human review queue**. A reviewer can approve a question, re-assign its topic, fix the text, or exclude it. |
| F13 | **Export** banks per subject and per topic as Markdown + images, print-ready PDF, and JSON. Every exported question shows its source (e.g. "0625/42/M/J/23 Q3"). |
| F14 | Support **incremental runs**: new papers added to the directory are processed without redoing finished work. Each pipeline stage can be re-run on its own. |

### Non-functional

- **Accuracy:** ≥ 98% of questions split correctly (right boundaries, no missing parts or options) and ≥ 90% top-1 topic accuracy on a hand-labelled golden set. Measure both per subject.
- **Traceability:** each question, asset and tag stores its source paper, page number(s) and bounding box, so any output can be checked against the original.
- **Cost / throughput:** bulk runs use the Claude **Message Batches API** (50% cost, asynchronous). Single-paper runs use the regular Messages API. The topic taxonomy is placed in the prompt so it can be **prompt-cached** across requests.
- **Idempotence:** a re-run with the same inputs and config gives the same database state. Each stage is keyed by the input content hash.
- **Copyright:** past papers are © the exam board. The tool is for personal or internal educational use only and does not publish the banks.

### Assumptions & open questions

- **Exam board:** we assume Cambridge (CAIE) IGCSE first (Physics 0625, Chemistry 0620, Biology 0610, Maths 0580). Other boards (e.g. Pearson Edexcel) plug in through a board profile (file-name parser + paper-type map + taxonomy). *Open: do we need Edexcel in v1?*
- **Paper-type map (CAIE):** Sciences Papers 1/2 = MCQ, 3/4 = theory, 5/6 = practical / alternative-to-practical (handled as theory). Maths 0580 has no MCQ paper; every paper is short-answer/structured (theory). The map lives in config, not code.
- **Input:** PDFs are digitally produced (have a text layer). Scanned PDFs go through the vision-based path (see Low-level Design) and get lower confidence.
- **Mark schemes:** linking answers from mark schemes is **out of scope for v1**. The schema leaves room for it (Phase 6).
- *Open:* should a multi-topic theory question appear in **every** matching topic bank, or only its primary topic's bank with cross-references? The default design uses primary + cross-reference and lets export include secondaries (`--include-secondary`).

## High-level Design

```mermaid
flowchart LR
    subgraph IN[Input]
        DIR[(Papers directory<br/>*.pdf)]
        TAX[(Topic taxonomies<br/>physics.yaml, chemistry.yaml,<br/>maths.yaml, biology.yaml)]
    end

    subgraph PIPE[Processing pipeline]
        ING[1. Paper Ingestor]
        LAY[2. Layout Extractor]
        SEG[3. Question Segmenter]
        AST[4. Asset Extractor]
        VAL[5. Validator]
        CLS[6. Topic Classifier]
        DED[7. Deduplicator]
    end

    subgraph LLM[Claude API]
        CL[claude-opus-5-5<br/>PDF + vision input<br/>structured outputs]
    end

    subgraph STORE[Question Bank Store]
        DB[(SQLite: papers, questions,<br/>parts, options, assets, tags)]
        FS[(Asset files<br/>PNG crops)]
    end

    REV[8. Review Console]
    EXP[9. Exporter]
    OUT[(Topic-wise banks<br/>Markdown / PDF / JSON)]

    DIR --> ING --> LAY --> SEG --> AST --> VAL --> CLS --> DED --> DB
    AST --> FS
    SEG <--> CL
    AST <-.fallback.-> CL
    CLS <--> CL
    TAX --> CLS
    VAL -- low confidence --> REV
    CLS -- low confidence --> REV
    REV --> DB
    DB --> EXP
    FS --> EXP
    EXP --> OUT

    classDef input fill:#dbeafe,stroke:#1d4ed8,color:#1e3a8a
    classDef pipe fill:#dcfce7,stroke:#15803d,color:#14532d
    classDef llm fill:#fef3c7,stroke:#b45309,color:#78350f
    classDef store fill:#ede9fe,stroke:#6d28d9,color:#3b0764
    classDef human fill:#fee2e2,stroke:#b91c1c,color:#7f1d1d
    classDef out fill:#cffafe,stroke:#0e7490,color:#164e63
    class DIR,TAX input
    class ING,LAY,SEG,AST,VAL,CLS,DED pipe
    class CL llm
    class DB,FS store
    class REV human
    class EXP,OUT out
```

### Storyline

1. **Ingestion.** The user runs `qbank ingest ./papers`. The **Paper Ingestor** walks the directory and hashes each PDF (SHA-256). It skips files already in the store with the same hash. It parses the file name against the board profile to get subject, session, year, paper and variant. If the name doesn't match, it reads the cover page text instead (syllabus code, "Paper 2 Multiple Choice (Extended)", session). Mark schemes and other non-question files are logged and skipped. Inserts are linked to their parent paper. Each accepted paper gets a `papers` row with `status = INGESTED`.

2. **Layout extraction.** The **Layout Extractor** opens the PDF with PyMuPDF and builds a page model. For every page it records:
   - text spans with bounding boxes and font info
   - embedded image and vector-drawing regions
   - a raster render at 200 DPI

   It labels likely furniture (headers, footers, margin text, dotted answer lines) using position and pattern rules. It finds **captions** (`Fig. n.m`, `Table n.m`) and **question anchors** (bold numbers at the left margin, `(a)`, `(i)`, `[n]` mark brackets, `[Total: n]`). If a page has no usable text layer, it is flagged `scanned` so later stages use vision only.

3. **Question segmentation.** The **Question Segmenter** sends the whole paper PDF to Claude as a `document` block, with the layout model's anchors as hints. Claude returns a **structured output** (JSON schema enforced): an ordered list of questions with parts, options, marks, page spans, and references to figures and tables (caption id + page + approximate bounding box). Paper type picks the prompt and schema: the MCQ schema has a stem plus options A–D; the theory schema has a part tree. Cross-page questions are merged here because Claude sees the whole document.

4. **Asset extraction.** For each figure/table reference, the **Asset Extractor** finds the exact region in the page model. It looks for the vector/image region next to the matching caption, joined with the hinted bounding box. It crops the region from the 200 DPI render and saves a PNG. Tables are cropped **and** transcribed. The text layer is used when the table is text-based; otherwise Claude transcribes it from the crop. MCQ options that are images are cropped the same way. If the deterministic match fails, the extractor uses Claude's bounding box and marks the asset `bbox_source = llm`.

5. **Validation.** The **Validator** runs deterministic checks:
   - question numbers run 1..N with no gaps
   - every MCQ has exactly four options
   - the part marks of each theory question add up to its `[Total]`
   - paper marks add up to the cover-page total
   - every referenced figure/table resolved to an asset
   - no question text contains furniture strings

   Failures don't stop the pipeline. They set `needs_review` with a reason and lower `extraction_confidence`.

6. **Topic classification.** The **Topic Classifier** loads the subject's taxonomy YAML and sends each question to Claude: text, table transcriptions, and the question's diagram crops as images. Claude returns a primary topic/sub-topic, optional secondary topics, per-part tags for theory questions, a confidence score, and a one-line rationale. All of these must be ids from the taxonomy (validated after parsing). The taxonomy sits at the front of the system prompt so it is cached across requests. Bulk runs go through the Batches API. Questions under the confidence threshold (default 0.7) go to review.

7. **Deduplication.** The **Deduplicator** normalises question text (lower-case, whitespace and numbering stripped) and computes a text hash plus a MinHash signature, and a perceptual hash (pHash) for each asset. Questions that match above the thresholds are grouped. The earliest source becomes canonical; the others are kept as `duplicate_of` links so source lists stay complete.

8. **Review.** The **Review Console** (CLI first; a small local web UI later) lists flagged items next to a render of the original page region. The reviewer approves, edits the text, re-assigns topics or excludes the item. Every decision is written to the store with `reviewed_by` / `reviewed_at`, and later automated re-runs don't overwrite it.

9. **Export.** `qbank export --subject physics --format pdf,md` makes the **Exporter** query canonical, non-excluded questions grouped by topic → sub-topic. It renders them through templates into one bank per topic, with diagrams inline, MCQ options laid out A–D, marks shown, and a source reference under each question. JSON export gives the full structured records for other tools.

## Low-level Design

### Component APIs

The system is a Python 3.12 package `qbank` with a Typer CLI. Each stage is a function that reads from and writes to the store, so stages can run on their own and be resumed.

```python
# ingest.py
def ingest_directory(root: Path, profile: BoardProfile, store: Store) -> IngestReport: ...
def parse_filename(name: str, profile: BoardProfile) -> PaperMeta | None: ...

# layout.py
def build_page_model(pdf_path: Path, dpi: int = 200) -> PaperLayout: ...

# segment.py
def segment_paper(paper: Paper, layout: PaperLayout, client: Anthropic) -> list[QuestionDraft]: ...

# assets.py
def extract_assets(paper: Paper, layout: PaperLayout, drafts: list[QuestionDraft],
                   asset_dir: Path, client: Anthropic) -> list[Asset]: ...

# validate.py
def validate_paper(paper: Paper, questions: list[Question]) -> list[ValidationIssue]: ...

# classify.py
def classify_questions(questions: list[Question], taxonomy: Taxonomy,
                       client: Anthropic, mode: Literal["sync", "batch"]) -> list[TopicTag]: ...

# dedupe.py
def find_duplicates(subject: Subject, store: Store) -> list[DuplicateGroup]: ...

# export.py
def export_bank(subject: Subject, formats: set[Format], out_dir: Path,
                include_secondary: bool = False, topics: list[str] | None = None) -> list[Path]: ...
```

**CLI surface**

| Command | Purpose |
|---------|---------|
| `qbank ingest <dir> [--board cambridge]` | Find and register papers |
| `qbank extract [--paper ID] [--force]` | Layout → segment → assets → validate |
| `qbank classify [--subject S] [--batch] [--force]` | Topic classification |
| `qbank dedupe [--subject S]` | Group duplicates |
| `qbank run <dir>` | Every stage, incremental |
| `qbank review [--subject S]` | Work through the review queue |
| `qbank export --subject S --format md,pdf,json [--topic T] [--include-secondary]` | Produce banks |
| `qbank stats` | Counts per subject/topic, review backlog, cost so far |

### Shared operational state

**Configuration (`qbank.toml`)**

```toml
[paths]
input_dir = "./papers"
data_dir  = "./data"          # sqlite db + assets/

[claude]
model = "claude-opus-5-5"
effort = "medium"             # Opus 5.5 default; raise to "high" if the golden set shows gains
use_batches = true

[thresholds]
classification_confidence = 0.7
dedupe_text_similarity = 0.92
dedupe_phash_distance = 6
```

**Board profile (`profiles/cambridge.yaml`)**

```yaml
filename_pattern: '^(?P<code>\d{4})_(?P<season>[smw])(?P<yy>\d{2})_(?P<kind>qp|ms|in|er|gt)_(?P<paper>\d)(?P<variant>\d)?\.pdf$'
subjects: { "0625": physics, "0620": chemistry, "0610": biology, "0580": maths }
seasons:  { m: Feb/March, s: May/June, w: Oct/Nov }
paper_types:
  physics:   { 1: mcq, 2: mcq, 3: theory, 4: theory, 5: theory, 6: theory }
  chemistry: { 1: mcq, 2: mcq, 3: theory, 4: theory, 5: theory, 6: theory }
  biology:   { 1: mcq, 2: mcq, 3: theory, 4: theory, 5: theory, 6: theory }
  maths:     { 1: theory, 2: theory, 3: theory, 4: theory }
```

**Topic taxonomy (`taxonomies/physics.yaml`, excerpt)**

```yaml
subject: physics
syllabus: "0625 (2026-2028)"
topics:
  - id: P4
    name: Electricity and magnetism
    subtopics:
      - { id: P4.3, name: Electric circuits, keywords: [series, parallel, potential divider] }
      - { id: P4.2.4, name: Resistance, keywords: [ohm, resistivity, I-V graph] }
```

**Database schema (SQLite)**

```sql
CREATE TABLE papers (
  id TEXT PRIMARY KEY,              -- e.g. "0625_s23_qp_42"
  sha256 TEXT UNIQUE NOT NULL,
  path TEXT NOT NULL,
  board TEXT, subject TEXT NOT NULL, year INT, session TEXT,
  paper_no INT, variant INT, paper_type TEXT CHECK (paper_type IN ('mcq','theory')),
  total_marks INT, insert_paper_id TEXT REFERENCES papers(id),
  status TEXT NOT NULL,             -- INGESTED|EXTRACTED|VALIDATED|CLASSIFIED|FAILED
  scanned BOOLEAN DEFAULT 0, error TEXT
);

CREATE TABLE questions (
  id TEXT PRIMARY KEY,              -- "<paper_id>:Q<n>"
  paper_id TEXT NOT NULL REFERENCES papers(id),
  number INT NOT NULL,
  qtype TEXT CHECK (qtype IN ('mcq','structured')),
  stem_md TEXT NOT NULL,            -- markdown; assets referenced as {{asset:<id>}}
  total_marks INT,
  page_start INT, page_end INT,
  extraction_confidence REAL,
  needs_review BOOLEAN DEFAULT 0, review_reason TEXT,
  excluded BOOLEAN DEFAULT 0,
  duplicate_of TEXT REFERENCES questions(id),
  reviewed_by TEXT, reviewed_at TEXT
);

CREATE TABLE question_parts (
  id TEXT PRIMARY KEY,              -- "<question_id>:a.ii"
  question_id TEXT NOT NULL REFERENCES questions(id),
  parent_part_id TEXT REFERENCES question_parts(id),
  label TEXT NOT NULL,              -- "(a)", "(ii)"
  ordinal INT NOT NULL,
  text_md TEXT NOT NULL,
  marks INT
);

CREATE TABLE mcq_options (
  question_id TEXT NOT NULL REFERENCES questions(id),
  label TEXT NOT NULL CHECK (label IN ('A','B','C','D')),
  text_md TEXT,                     -- null when the option is image-only
  asset_id TEXT REFERENCES assets(id),
  PRIMARY KEY (question_id, label)
);

CREATE TABLE assets (
  id TEXT PRIMARY KEY,
  paper_id TEXT NOT NULL REFERENCES papers(id),
  question_id TEXT REFERENCES questions(id),
  part_id TEXT REFERENCES question_parts(id),
  kind TEXT CHECK (kind IN ('diagram','graph','photo','table','option_image')),
  caption TEXT,                     -- "Fig. 2.1"
  page INT NOT NULL,
  bbox TEXT NOT NULL,               -- JSON [x0,y0,x1,y1] in PDF points
  bbox_source TEXT CHECK (bbox_source IN ('layout','llm','manual')),
  file_path TEXT NOT NULL,
  table_md TEXT,                    -- transcription when kind='table'
  phash TEXT
);

CREATE TABLE topic_tags (
  question_id TEXT NOT NULL REFERENCES questions(id),
  part_id TEXT REFERENCES question_parts(id),   -- null = whole question
  topic_id TEXT NOT NULL,           -- taxonomy id, e.g. "P4.3"
  role TEXT CHECK (role IN ('primary','secondary')),
  confidence REAL,
  rationale TEXT,
  source TEXT CHECK (source IN ('model','reviewer')),
  taxonomy_version TEXT NOT NULL,
  PRIMARY KEY (question_id, part_id, topic_id)
);

CREATE TABLE llm_calls (             -- cost and debugging audit
  id INTEGER PRIMARY KEY, stage TEXT, paper_id TEXT, question_id TEXT,
  model TEXT, input_tokens INT, output_tokens INT, cache_read_tokens INT,
  batch_id TEXT, created_at TEXT
);
```

### 1. Paper Ingestor

- Matches file names against the profile regex first. If that fails, it reads page 1's text and matches the syllabus code, paper title and session strings.
- Paper ids come from the content (`<code>_<season><yy>_qp_<paper><variant>`), so renamed duplicates of the same file collapse to one row through `sha256`.
- Output: `IngestReport { added, skipped_existing, skipped_non_qp: [(path, reason)], unidentified: [path] }`. Unidentified files are listed so the user can rename them or add a manual mapping in `overrides.yaml`.

### 2. Layout Extractor

- Uses PyMuPDF (`page.get_text("dict")`, `page.get_images()`, `page.get_drawings()`, `page.get_pixmap(dpi=200)`).
- Furniture rules (configurable per board):
  - top/bottom 5% bands
  - rotated margin text
  - lines made only of `.` characters
  - strings matching `© UCLES`, `[Turn over`, `BLANK PAGE`, `DO NOT WRITE`
- Graphics clustering: vector drawings and images whose bounding boxes are within ~12 pt of each other are joined into one *graphic region*. A caption is attached to the nearest graphic region above or below it.
- Output `PaperLayout { pages: [PageModel{spans, graphic_regions, captions, anchors, furniture, raster_path, scanned}] }`, cached on disk as JSON plus PNGs.

### 3. Question Segmenter

- One Claude request per paper (CAIE papers are 12–24 pages, well under the 600-page PDF limit). Request contents:
  - the PDF as a base64 `document` block
  - a compact anchor/caption hint list from the layout model
  - `output_config.format` with the paper type's JSON schema
- Model `claude-opus-5-5`, adaptive thinking, effort from config, `max_tokens` around 64k, streamed with `get_final_message()` so long outputs don't time out. The server-side refusal fallback (`fallbacks: "default"`) is enabled.
- Theory schema (simplified):

```json
{
  "questions": [{
    "number": 3, "page_start": 6, "page_end": 8, "total_marks": 9,
    "stem": "Fig. 3.1 shows a circuit ...",
    "figure_refs": [{"caption": "Fig. 3.1", "page": 6, "bbox_norm": [0.12, 0.30, 0.88, 0.55]}],
    "parts": [{"label": "(a)", "text": "...", "marks": null,
               "parts": [{"label": "(i)", "text": "Calculate ...", "marks": 2, "figure_refs": []}]}]
  }]
}
```

- MCQ schema: `{number, page, stem, figure_refs, options: [{label, text|null, is_image, bbox_norm|null}]}`. The prompt says options must be copied **verbatim**, and that diagrams forming the options must be reported as image options rather than described in words.
- Maths: the prompt asks for expressions as LaTeX inside `$…$`. Answer lines such as `Answer ........ [2]` are dropped, and the mark value is kept.

### 4. Asset Extractor

- Resolution order for each `figure_ref`:
  1. A caption match in the layout model for the same page, then its attached graphic region.
  2. The graphic region with the largest IoU against the LLM's `bbox_norm` (scaled to page points).
  3. The raw LLM `bbox_norm`, padded by 4%. Marked `bbox_source = llm`; confidence is reduced.
- Crops come from the 200 DPI render. Graphics that are pure vector can also be exported as SVG (optional) for sharper PDFs.
- Table transcription: if the region has text spans in a grid, rebuild the table from the span positions. Otherwise send the crop to Claude for Markdown transcription. The crop is always kept, so the exported bank can show the original table as well.
- Inserts: references to "the insert" resolve against the linked insert paper's layout.

### 5. Validator

Issues have codes (`NUMBER_GAP`, `MCQ_OPTION_COUNT`, `MARKS_MISMATCH`, `UNRESOLVED_ASSET`, `FURNITURE_LEAK`, `EMPTY_STEM`). Each code has a weight. `extraction_confidence = 1 − Σ weights`, clipped to [0,1]. Any issue sets `needs_review`.

### 6. Topic Classifier

- Prompt layout, for caching: `system` = instructions + full taxonomy YAML (stable, with a `cache_control` breakpoint). The user message holds the question text, parts, table transcriptions and asset images (only that question's own images).
- Output schema: `{primary: {topic_id, subtopic_id}, secondary: [...], part_tags: [{part_label, topic_id}], confidence: 0..1, rationale}`. After parsing, ids are checked against the taxonomy. An unknown id causes one retry with the error, then a send to review.
- `mode="batch"` builds one batch request per question with `custom_id = question_id` and polls until the batch ends. Results are matched by `custom_id`, never by position.
- Reviewer tags (`source = reviewer`) are never overwritten. Model tags are re-made only when `taxonomy_version` changes or `--force` is passed.

### 7. Deduplicator

- Runs within a subject only. Candidates come from MinHash LSH on normalised text (threshold from config). A candidate pair is confirmed when its assets' pHash distances are within the threshold too, or when neither question has assets.
- Canonical = earliest session, with ties broken by lower variant. Topic tags from the canonical question are shown for the whole group.

### 8. Review Console

- `qbank review` shows items one at a time: rendered text, asset thumbnails (opened in the system viewer), the original page crop, issue codes and proposed topics.
- Actions: `approve`, `retag <topic_id>`, `edit` (opens `$EDITOR` on the question's Markdown), `exclude`, `skip`.
- Later: a local web UI (FastAPI + simple HTML) built on the same store API.

### 9. Exporter

- Jinja2 templates → Markdown. PDF is built from HTML (Markdown → HTML → WeasyPrint), with KaTeX/MathJax pre-rendering for maths.
- Layout: one file per topic (`out/physics/P4.3-electric-circuits.pdf`) plus a combined subject volume with a table of contents. MCQ options go in a 2×2 grid when they are images. Marks are right-aligned. The source line reads `Source: 0625/42/M/J/23 Q3 (also: 0625/41/M/J/23 Q3)`.
- `--include-secondary` adds questions whose secondary topic matches, labelled "Also relevant".

## Test Plan

**Golden set:** 2 papers per paper type per subject (≈ 24 papers), labelled by hand with question boundaries, parts, options, assets and topics. It is stored under `tests/golden/` and drives the accuracy metrics in the Requirements.

| Area | Unit tests | Integration tests |
|------|-----------|-------------------|
| Ingestor | File-name parsing for every season/kind/variant; cover-page fallback; skip non-QP files; hash de-dupe | Ingest a mixed directory (QP, MS, IN, junk files) → expected report |
| Layout | Furniture rules, caption detection, graphic clustering on fixture pages | Page model of a golden paper matches the snapshot |
| Segmenter | Schema-to-dataclass mapping; LaTeX/whitespace normalisation (with recorded Claude responses) | Live run on golden papers: boundary accuracy ≥ 98%, every MCQ has 4 options |
| Assets | Caption→region matching; IoU fallback; bbox scaling; table rebuild from spans | Golden assets: crop IoU ≥ 0.9 against the hand-labelled boxes |
| Validator | Each issue code fires on a crafted bad input and stays silent on a good one | — |
| Classifier | Taxonomy id validation, retry path, batch result matching by `custom_id` (mocked client) | Golden topics: top-1 ≥ 90% per subject; confidence calibration check |
| Dedupe | Normalisation, MinHash thresholds, canonical choice | Known re-used questions across variants are grouped |
| Exporter | Template rendering of MCQ image options, nested parts, maths | End-to-end `qbank run` + `export` on 3 papers → PDF renders, every asset referenced |
| Incremental | Stage skip on unchanged hash; reviewer edits survive `--force` re-classification | Add a new paper to a processed directory → only that paper is processed |

Live Claude tests are marked `@pytest.mark.live` and run on demand, since they cost money. Unit tests use recorded responses.

## Implementation Phases

1. **Foundations:** package skeleton, config, board profile, taxonomy loader, SQLite schema and `Store` API, CLI scaffold, Paper Ingestor and its tests.
2. **Layout + segmentation:** Layout Extractor, Question Segmenter (MCQ and theory schemas), Validator. Milestone: questions with text and marks extracted from golden papers.
3. **Assets:** caption/region matching, crops, table transcription, MCQ image options, insert linking. Milestone: golden-set asset IoU target met.
4. **Classification:** taxonomies for all four subjects, classifier (sync + batch), prompt caching, review queue CLI. Milestone: golden-set topic accuracy target met.
5. **Dedupe + export:** Deduplicator, Markdown/PDF/JSON exporters, `qbank run` incremental orchestration, `stats` with cost reporting.
6. **Hardening:** scanned-PDF path, golden-set regression suite in CI, full Test Plan covered, code coverage > 80%. *Optional follow-ons:* mark-scheme answer linking, web review UI, Edexcel board profile.
