# Embeddings, Clustering & Vectorization Workshop

**Student** — Sukhchain Singh  
**College** — Conestoga College  
**Course** — PROG8245, Machine Learning Programming  
**Assignment** — Lab 3, Embeddings, Clustering & Vectorization Workshop

> Draft explanations for my review and approval.

## Overview

I will collect and prepare text from a real dataset, train Word2Vec and GloVe on the same corpus, and compare what the two models learn for my use case.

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

## Development status

Phase 1 covers project setup. The tutorial needs NLTK's `punkt`, `punkt_tab`, and Brown corpus resources. The pretrained GloVe example also expects a local vector file. Those resources are handled separately from the Python packages.

- Dataset description — Pending selection.
- Dataset source and link — Pending selection.
- Dataset license — Pending verification after selection.
