# PDFMuenster Remediation & Evaluation

**Accessible PDFs from existing PDFs. Open-source.**

[![Python](https://img.shields.io/badge/Python-3.12%2B-blue.svg)](https://www.python.org/)
[![PDF/UA](https://img.shields.io/badge/PDF%2FUA-1%20%7C%202-green.svg)](pdfeval/README.md)
[![veraPDF](https://img.shields.io/badge/validated%20with-veraPDF%201.30-orange.svg)](https://verapdf.org/)

PDFMuenster turns untagged or badly tagged PDFs into tagged PDFs with a real structure tree, alternative texts,
document language, title and bookmarks. No Word, LaTeX or other source file is needed. **GenAI is what makes the result accessible, not only valid.** Rules can tag the structure of a PDF, but they cannot
describe what a chart shows or choose a title that tells the reader what the document is about. PDFMuenster uses
GenAI models for exactly these tasks:

- **Alt text and long descriptions** for figures and charts
- **Document titles** that describe the content instead of repeating a file name or chapter heading
- **Complex tables** without ruling lines, and **formulas** as MathML with spoken text
- **Structure refinement** for headings and reading order where the rules are uncertain

In the final evaluation on 44 documents, the GenAI pipelines raised the quality score Q from 0.80 (rules only) to 0.84,
and the share of outputs passing veraPDF from 31/44 to 44/44, because every figure received alt text.

GenAI is used under control. Models only *propose* structure and texts for content that is already on the page, and
the PDF is written by a deterministic writer. Every proposal is checked, and a step that fails is reported. Without a GenAI provider, PDFMuenster still runs fully offline with the rule-based pipeline.

- **How good is the result?** On 14 real documents (213 pages) the quality score Q rises from 0.43 to 0.90, and all
  14 outputs pass veraPDF ([benchmark](#benchmark))
- **Scanned PDFs?** Yes. OCR with RapidOCR, PaddleOCR or Tesseract ([OCR](#ocr-for-scanned-pdfs))
- **Tables, formulas, figures?** Yes. Table structure, MathML and spoken text for formulas, alt text for figures
  ([pipelines](#which-pipeline-should-i-use))
- **Does my document leave my machine?** Only if you enable a GenAI provider. Without one, everything runs locally
  ([GenAI](#genai))
- **CLI or API?** Both. The command line tool and the REST API share one core ([quick start](#quick-start))

The command line tool is called `pdfa11y`.

## Get Started in 5 Minutes

### Option 1: Docker (recommended)

**Requires**: only [Docker](https://docs.docker.com/get-docker/) (Windows: Docker inside WSL 2). The image already
contains veraPDF, Java, Tesseract, PDFMuenster and pdfeval.

```bash
git clone https://github.com/Glutarios66/PDFMuenster.git && cd PDFMuenster
docker compose up --build -d                       # first build takes a few minutes
```

The API now runs at `http://127.0.0.1:8000` (interactive documentation at `/docs`). To use the command line inside
the container, put your PDF into the `work/` folder:

```bash
docker compose exec api pdfa11y process /work/my.pdf -o /work/out
```

`work/out/remediated.pdf` is the accessible PDF. For GenAI, add your key to `.env` (see [GenAI](#genai)) and run
`docker compose up -d` again. RapidOCR and PaddleOCR download their models on the first scanned PDF. On Apple Silicon
the image runs emulated (x86), so it is slower than a local installation.

### Option 2: Local installation

**Requires**: Python 3.12+ and [uv](https://docs.astral.sh/uv/). Optional: veraPDF (`brew install verapdf`) for
PDF/UA validation and Tesseract (`brew install tesseract`) as OCR fallback. Without veraPDF, validation is reported as
`not_run`.

```bash
git clone https://github.com/Glutarios66/PDFMuenster.git && cd PDFMuenster
uv sync
uv run pdfa11y process my.pdf -o out/
```

`out/remediated.pdf` is the accessible PDF. The run also prints which pipeline was chosen and why.

## What Problems Does This Solve?

| Problem | Solution |
|---------|----------|
| **PDF has no tags**: screen readers read it as one block of text or in the wrong order | Structure tree with headings, paragraphs, lists, tables and figures, bound to the exact content on the page |
| **Figures and formulas have no text alternative** | Alt text and long descriptions for figures, MathML and spoken text for formulas |
| **Existing tags are wrong or incomplete** | Usable tags are kept and repaired; unusable tags are rebuilt |
| **Scanned pages contain no text** | OCR adds an invisible text layer that is tagged like normal text |
| **Unclear whether the result is accessible** | Every output is checked with veraPDF and evaluated against 43 requirements (28 core, 15 supplemental) |
| **Faulty document elements**: links are plain text or lead nowhere, no bookmarks, search and copy return wrong text | URLs, table of contents and references become working links, dead links are repaired, bookmarks are added, and text can be searched and copied correctly |

## Capability Matrix

| Capability | Supported | Needs GenAI |
|------------|-----------|-------------|
| **Structure** | | |
| Headings with levels, paragraphs, lists | Yes | No |
| Reading order (multi-column, side notes) | Yes | Optional |
| Tables with header cells | Yes | Optional (complex tables) |
| Footnotes, captions, links, form fields | Yes | No |
| Headers, footers and page numbers as artifacts | Yes | No |
| Keep and repair existing tags | Yes | No |
| **Content** | | |
| Document title and language | Yes | Optional (better title) |
| Bookmarks from headings | Yes | No |
| Alt text and long descriptions for figures | Yes | Yes |
| Formulas as MathML with spoken text | Yes | Optional |
| OCR for scanned pages | Yes | No |
| **Output and checks** | | |
| PDF/UA-1 and PDF/UA-2 output | Yes | No |
| veraPDF validation | Yes | No |
| Independent evaluation (pdfeval) | Yes | Optional (semantic part) |

## Benchmark

The evaluation used 109 PDFs. The main set has 44 PDFs: 14 real documents (213 pages: reports, theses, brochures,
scientific papers, scans) and 30 one-page excerpts from the OpenDataLoader benchmark. Further sets checked the
preservation of existing tags (4 tagged PDFs), OCR and PDF 2.0 (6 modified PDFs), and whether pdfeval detects
deliberately inserted errors (7 PDFs). All outputs were evaluated with pdfeval 2.2.0 and veraPDF 1.30.0. Q combines
the technical score T and the semantic score S (GenAI judge, one run).

### PDFMuenster pipelines (44 documents)

| Pipeline | Q | T | S | veraPDF passed |
|----------|---|---|---|----------------|
| Original PDF (unchanged) | 0.409 | 0.568 | 0.753 | 0/44 |
| baseline (no GenAI) | 0.801 | 0.973 | 0.807 | 31/44 |
| baseline + GenAI title | 0.817 | 0.974 | 0.852 | 31/43 |
| figures (GenAI alt text) | 0.836 | 0.989 | 0.882 | 43/43 |
| **hybrid** | **0.840** | 0.988 | **0.889** | **44/44** |
| **auto** | 0.837 | 0.988 | 0.880 | **44/44** |

With `auto`, 22 of the 44 outputs met all core requirements, 15 did not, and for 7 the evaluation could not
decide every requirement.

### Comparison with other tools (14 real documents)

| Pipeline | Q | T | S | veraPDF passed | Median time per document |
|----------|---|---|---|----------------|--------------------------|
| Original PDF (unchanged) | 0.430 | 0.713 | 0.698 | 0/14 | — |
| **hybrid** | **0.904** | 0.977 | **0.831** | **14/14** | 154 s |
| **auto** | 0.900 | 0.977 | 0.823 | **14/14** | 139 s |
| baseline (no GenAI) | 0.869 | 0.942 | 0.796 | 4/14 | 25 s |
| paddle_layout | 0.846 | 0.926 | 0.766 | 7/14 | 31 s |
| doclayout_yolo | 0.843 | 0.934 | 0.753 | 8/14 | 23 s |
| docling | 0.790 | 0.920 | 0.786 | 3/14 | 21 s |
| opendataloader | 0.789 | 0.925 | 0.778 | 3/14 | 10 s |
| opendataloader_tagged | 0.457 | 0.849 | 0.592 | 1/14 | 10 s |

> Scores in [0, 1], higher is better. `paddle_layout`, `doclayout_yolo`, `docling` and `opendataloader` take the
> structure from the named tool and write it with PDFMuenster; `opendataloader_tagged` uses OpenDataLoader's own
> tagged-PDF writer. GenAI: uniGPT (Universität Münster). For GPT.pdf, `baseline` uses an earlier output (the final
> code produced a table defect there).

## Which Pipeline Should I Use?

| Your document | Pipeline | GenAI | Command |
|---------------|----------|-------|---------|
| Don't know / mixed | **auto** (default) | if configured | `uv run pdfa11y process file.pdf` |
| Must stay offline | baseline | No | `uv run pdfa11y process file.pdf -p baseline` |
| Many figures or charts | figures | Yes | `uv run pdfa11y process file.pdf -p figures` |
| Complex tables, formulas, long documents | hybrid | Yes | `uv run pdfa11y process file.pdf -p hybrid` |
| Already tagged, tags mostly fine | preserve | No | `uv run pdfa11y process file.pdf -p preserve` |
| Scanned PDF | auto or baseline (OCR starts automatically) | Optional | `uv run pdfa11y process scan.pdf` |

`auto` looks at the document (tags, scans, figures, tables, formulas) and picks one of the other pipelines. All 18
pipelines: `uv run pdfa11y pipelines list`. Pipelines are YAML files in `src/pdfa11y/config/pipelines/`. To build
your own, copy one, edit it, check it with `uv run pdfa11y pipelines validate my.yaml` and run it with `-p my.yaml`.

## Quick Start

### Command Line

```bash
uv run pdfa11y process report.pdf -o out/          # one file
uv run pdfa11y batch folder/ -p auto               # a whole folder
uv run pdfa11y evaluate report.pdf                 # check only, no changes
uv run pdfa11y inspect out/remediated.pdf          # show the structure tree
uv run pdfa11y capabilities                        # what is installed (veraPDF, OCR, GenAI)
```

### REST API

Every request needs an API key, except in the Docker container and with `PDFA11Y_API_AUTH=off` (local use only, never
on a server reachable from the internet).

```bash
uv run pdfa11y keys create --name "me" --admin     # prints the key once
uv run pdfa11y serve --port 8000

curl -H "X-API-Key: pa11y_..." -F file=@report.pdf -F pipeline=auto localhost:8000/jobs/remediate
curl -H "X-API-Key: pa11y_..." localhost:8000/runs/<run-id>                       # status
curl -fH "X-API-Key: pa11y_..." -o out.pdf localhost:8000/runs/<run-id>/artifacts/output_pdf
```

Processing is asynchronous: `POST /jobs/remediate` returns a job ID and run IDs, and the PDF can be downloaded once the
run is `succeeded` or `partial`. Other endpoints: `/jobs/batch` (several files, field `files`), `/jobs/evaluate`
(check only), `/jobs/compare` (several pipelines), `/runs/<run-id>/rerun` (rerun with edited alt texts or roles). Keys
are managed with `pdfa11y keys create | list | revoke`; `--no-ai` creates a key without GenAI. Interactive
documentation: `http://127.0.0.1:8000/docs`.

### Docker

```bash
docker compose up --build -d                       # API at http://127.0.0.1:8000
```

The image contains veraPDF, Java and Tesseract. On Windows, use WSL 2.

## GenAI

Without a GenAI provider, PDFMuenster runs fully offline with `baseline`, and `auto` stays on the rule-based pipelines.
To enable GenAI, put your key in `.env` (template: `.env.example`). With a key, document content is sent to that
provider:

```bash
# AI config
UNIGPT_API_KEY=...
PDFA11Y_LLM_PROVIDER=unigpt
PDFA11Y_LLM_MODEL=gemma-4-31B-it
PDFA11Y_VLM_PROVIDER=unigpt
PDFA11Y_VLM_MODEL=gemma-4-31B-it

# or Anthropic / OpenAI / Gemini
ANTHROPIC_API_KEY=...                              # OPENAI_API_KEY / GEMINI_API_KEY
PDFA11Y_LLM_PROVIDER=anthropic                     # openai / gemini (also set PDFA11Y_LLM_MODEL)
PDFA11Y_VLM_PROVIDER=anthropic
```

Cost limits per run: `PDFA11Y_MAX_CREDITS` (uniGPT) and `PDFA11Y_MAX_COST_USD` (other providers). Over the REST API,
users can send their own OpenAI, Anthropic or Gemini key with each request (`X-AI-Key` header); it is kept in memory
only.

## OCR for Scanned PDFs

OCR starts automatically for pages without text. RapidOCR is the default; it downloads its models on first use.

```bash
uv run pdfa11y process scan.pdf                    # RapidOCR, fallback PaddleOCR, then Tesseract
uv run pdfa11y process scan.pdf -p paddleocr       # choose an engine
uv run pdfa11y process scan.pdf --no-ocr           # switch OCR off
```

| Engine | Pipeline | Extra install |
|--------|----------|---------------|
| RapidOCR (default) | `rapidocr` | none (isolated environment, created on first use) |
| PaddleOCR | `paddleocr` | none (isolated environment, created on first use) |
| Tesseract | fallback | `brew install tesseract` / `apt install tesseract-ocr` |

## Output

Each run writes to `var/storage/runs/<run-id>/`; `-o` copies the PDF there as `remediated.pdf`.

| File | Content |
|------|---------|
| `output.pdf` | the accessible PDF |
| `evaluation_report.json` | results of the internal checks per requirement |
| `verapdf_report.json` | veraPDF findings |
| `pdfeval_report.html` | independent evaluation (T, failed requirements) |
| `execution_report.json` | chosen pipeline and reason, tools per stage |
| `ir.json` | the document structure; can be edited and written again (`pdfa11y ir`, `pdfa11y rerun`) |

## Evaluation with pdfeval

`pdfeval/` is a separate tool that checks any PDF, from any source, against the 43 requirements. It does not depend on
PDFMuenster.

```bash
cd pdfeval && uv sync
uv run pdfeval evaluate remediated.pdf --original original.pdf -o reports/
```

Details: [pdfeval/README.md](pdfeval/README.md).

## Frequently Asked Questions

### Is the output PDF/UA compliant?

PDFMuenster sets the PDF/UA identification only if veraPDF validates the file. veraPDF checks the machine-checkable
rules; whether alt texts or headings are meaningful is assessed by pdfeval.

### Does PDFMuenster change how my document looks?

Almost never. Tags, metadata and invisible text are added, and every tag points to content that is already on the
page. Visible changes are limited to text colours with too little contrast and fonts that had to be embedded.

### What happens if a GenAI provider fails?

The step is skipped or the pipeline reports `unavailable`. PDFMuenster never reports a missing step as success.

## Project

PDFMuenster is part of the Master's thesis *Design and Implementation of an Open-Source API Framework for PDF
Accessibility Using GenAI* (Universität Münster).

The repository has no licence file yet. All Python dependencies are permissively licensed (MIT, BSD, Apache-2.0,
MPL-2.0); veraPDF, Tesseract and the OCR engines run as separate programs. PyMuPDF (AGPL) is deliberately not used.
