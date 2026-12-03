# Knowledge graphs and LLMs: hands-on material

Practical sessions for a course on knowledge graphs and large language models.

| TP | Topic | Notebook |
| --- | --- | --- |
| TP 1 | Knowledge graph embeddings with PyKEEN, on a *A Song of Ice and Fire* knowledge graph | [`TP1_GoT/TP1_GoT_KGE.ipynb`](TP1_GoT/TP1_GoT_KGE.ipynb) [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/SoulardThibaut/kg-llm-course-data/blob/main/TP1_GoT/TP1_GoT_KGE.ipynb) |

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

## Licences and attribution

See [`LICENSE.md`](LICENSE.md). In short: the Wikidata part is CC0; the part from An API of Ice and Fire is redistributed under its BSD-style licence, whose notice is reproduced there. *A Song of Ice and Fire* and its world are the property of George R. R. Martin; the data are used for teaching, without claim of ownership.
