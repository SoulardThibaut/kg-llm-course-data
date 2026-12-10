# Knowledge graphs and LLMs: hands-on material

Practical sessions and slides for a course on knowledge graphs and large language models.

| TP | Topic | Notebook |
| --- | --- | --- |
| TP 1 | Knowledge graph embeddings with PyKEEN, on a *A Song of Ice and Fire* knowledge graph | [`TP1_GoT/TP1_GoT_KGE.ipynb`](TP1_GoT/TP1_GoT_KGE.ipynb) [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/SoulardThibaut/kg-llm-course-data/blob/main/TP1_GoT/TP1_GoT_KGE.ipynb) |
| TP 2 | Language models and knowledge graphs: RAG, extraction, Graph RAG, text-to-SPARQL, on the same world | [`TP2_GoT/TP2_GoT_LLM_KG.ipynb`](TP2_GoT/TP2_GoT_LLM_KG.ipynb) [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/SoulardThibaut/kg-llm-course-data/blob/main/TP2_GoT/TP2_GoT_LLM_KG.ipynb) |

## Slides

| Session | Topic | Slides |
| --- | --- | --- |
| 1 | Knowledge graph embeddings | [`slides/Session1_KG_embeddings.pdf`](slides/Session1_KG_embeddings.pdf) |
| 2 | Language models and knowledge graphs | [`slides/Session2_LLMs_and_KGs.pdf`](slides/Session2_LLMs_and_KGs.pdf) |

## Running TP 1

**On Google Colab (recommended).** Click the badge above, then **Runtime → Change runtime type → T4 GPU**. The notebook installs its packages and downloads the data from this repository by itself.

**On your own machine.** Clone the repository, install the packages once, and open the notebook from the `TP1_GoT/` folder (it finds the data in `TP1_GoT/data/`):

```bash
pip install pykeen adjustText seaborn scikit-learn pandas matplotlib jupyter
jupyter notebook TP1_GoT/TP1_GoT_KGE.ipynb
```

A GPU is not required: everything works on a CPU, only more slowly.

The notebook is not graded and is not meant to be finished in one session: it is a playground. Cells marked **TODO** are yours to complete, each with a folded hint below it; questions in *italics* are there to make you think. Parts 0 to 7 follow the lecture; Parts 8 to 11 are there to explore.

## The TP 1 dataset

The graph is rebuilt from two open sources:

* **An API of Ice and Fire** (<https://anapioficeandfire.com>), based on the books: characters, houses, allegiances, families, regions, seats, cultures, books;
* **Wikidata** (<https://www.wikidata.org>): items present in *A Song of Ice and Fire* (Q45875), its novels, or *Game of Thrones* (Q23572): family, places of birth and death, killers, battles, titles, occupations.

| File | Content |
| --- | --- |
| `got_merged.tsv` | Both sources merged on the alignment: the main graph of the TP (15,392 triples, 2,798 entities, 33 relations) |
| `got_books.tsv` | Graph from An API of Ice and Fire |
| `got_wikidata.tsv` | Graph from Wikidata |
| `got_alignment.tsv` | Books entity / Wikidata entity / QID pairs that denote the same thing (188 pairs) |
| `got_entities.tsv` | Entity, coarse type, source and a short text description |

The triple files are tab-separated, without header: `head <TAB> relation <TAB> tail`. The raw data were downloaded in November 2026.

## Running TP 2

**On Google Colab (recommended).** Click the TP 2 badge above, then **Runtime → Change runtime type → T4 GPU**. The notebook runs an open language model, **Qwen2.5-3B-Instruct**, on the GPU: free, no account needed. It installs its packages and downloads the data from this repository by itself. Optionally, it can use Claude through the Anthropic API instead (paid, needs an API key stored as a Colab secret named `ANTHROPIC_API_KEY`).

**On your own machine.** A GPU with about 8 GB of memory is needed for the 3B model; without a GPU the notebook falls back to Qwen2.5-0.5B-Instruct, which runs everything but answers poorly. Clone the repository, then:

```bash
pip install torch transformers accelerate sentence-transformers rdflib pykeen networkx anthropic pandas jupyter
jupyter notebook TP2_GoT/TP2_GoT_LLM_KG.ipynb
```

Like TP 1, the notebook is not graded and is not meant to be finished in one session. Parts 0 to 8 are the main path; Parts 9 to 12 are there to explore. Every LLM answer is cached in `llm_cache.json`, so re-running a cell costs nothing. The extraction of Part 3 is the longest step (about 10 minutes on a T4 GPU); if you skip it, a safety-net cell loads a graph extracted beforehand.

## The TP 2 dataset

| File | Content |
| --- | --- |
| `corpus.jsonl` | 62 documents: the first ~3,000 characters of pages of *A Wiki of Ice and Fire* (<https://awoiaf.westeros.org>) on main characters, the great houses, their seats and the Red Wedding, each with the URL of its source page. Downloaded in November 2026 |
| `questions.tsv` | 14 questions (5 single-fact, 5 two-hop, 4 global) with reference answers and the keywords used for automatic scoring |
| `got_merged.tsv`, `got_entities.tsv` | The TP 1 graph and its entity descriptions (same files as in `TP1_GoT/data/`) |
| `extracted_reference.tsv` | Triples extracted from the corpus by Qwen2.5-3B-Instruct with the prompt of Part 3, used only by a safety net |

## Licences and attribution

See [`LICENSE.md`](LICENSE.md). In short: the Wikidata part is CC0; the part from An API of Ice and Fire is redistributed under its BSD-style licence, whose notice is reproduced there; the TP 2 corpus, taken from *A Wiki of Ice and Fire*, is under CC BY-SA, and so are the triples extracted from it. *A Song of Ice and Fire* and its world are the property of George R. R. Martin; the data are used for teaching, without claim of ownership.
