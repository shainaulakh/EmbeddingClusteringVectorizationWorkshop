# Embeddings, Clustering & Vectorization Workshop

**Student** — Sukhchain Singh  
**College** — Conestoga College  
**Course** — PROG8245, Machine Learning Programming  
**Assignment** — Lab 3, Embeddings, Clustering & Vectorization Workshop

> Draft explanations for my review and approval.

## Overview

I am using three Jane Austen novels to explore relationships between words in English literature. I prepared one set of sentences for both Word2Vec and GloVe so I can later compare what they learn from the same text.

The workshop covers tokenization and text normalization, Word2Vec with CBOW and Skip-gram, and GloVe using word co-occurrence counts. The tutorial also shows how to group words with hierarchical clustering and display the groups in a dendrogram.

## Project files

| File | Purpose |
| --- | --- |
| `EmbeddingClusteringVectorizationWorkshop.ipynb` | Instructor tutorial and workshop instructions |
| `requirements.txt` | Python packages for the tutorial and notebook setup |
| `README.md` | Project overview and setup steps |
| `.gitignore` | Rules for keeping local files and downloaded resources out of Git |

## Setup on Windows

Open a Conda prompt in the repository folder. If you already have the `embeddings-workshop` environment, skip the create command.

```powershell
conda create -n embeddings-workshop python=3.11.18 pip
conda activate embeddings-workshop
python --version
python -s -m pip install -r requirements.txt
```

In VS Code, install the Microsoft Python and Jupyter extensions. Open the repository folder and then open `EmbeddingClusteringVectorizationWorkshop.ipynb`. Click **Select Kernel**, choose **Python Environments**, and select `embeddings-workshop` (Python 3.11.18).

## Dataset and corpus counts

The dataset is the Jane Austen subset of the NLTK Project Gutenberg corpus. Each file contains one English novel. The notebook reads the local NLTK corpus directly. NLTK lists its Gutenberg selections as public domain. [NLTK corpus documentation](https://www.nltk.org/book/ch02.html#project-gutenberg-electronic-texts) · [NLTK dataset licenses](https://github.com/nltk/nltk_data/blob/gh-pages/DATASET-LICENSES.md#public-domain) · [Project Gutenberg](https://www.gutenberg.org/)

| NLTK file | Original book | Raw characters |
| --- | --- | ---: |
| `austen-emma.txt` | [Emma](https://www.gutenberg.org/ebooks/158) | 887,071 |
| `austen-persuasion.txt` | [Persuasion](https://www.gutenberg.org/ebooks/105) | 466,292 |
| `austen-sense.txt` | [Sense and Sensibility](https://www.gutenberg.org/ebooks/161) | 673,022 |
| **Total** | **3 documents** | **2,026,385** |

| Measure | Before normalization | After normalization |
| --- | ---: | ---: |
| Sentences | 15,980 | 15,940 |
| Tokens | 431,235 | 358,485 |

The final vocabulary has **10,124** distinct lowercase words. Raw counts include the supplied headers and chapter labels. The first token count includes punctuation and other non-word tokens.

## Reproduce Phase 2

1. Open the repository folder in VS Code and select the `embeddings-workshop` kernel.
2. Run the first code cell, **Resource setup for the instructor tutorial and my workshop**. It checks the local `nltk_data` folder and downloads missing copies of `punkt`, `punkt_tab`, `gutenberg`, and `brown`. The first download needs internet access. Brown supports the instructor's clustering tutorial.
3. Run the code cells under **Individual workshop implementation** from top to bottom. The validation cell prints the counts and checks `processed_sentences`.

Phase 2 document collection and preprocessing are complete. Word2Vec and GloVe training are pending. The original pretrained GloVe example requires `./glove.6B.50d/glove.6B.50d.txt`, so use the targeted steps above for Phase 2.
