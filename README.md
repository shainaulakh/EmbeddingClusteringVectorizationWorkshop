# Embeddings, Clustering & Vectorization Workshop

- **Student** — Sukhchain Singh
- **College** — Conestoga College
- **Course** — PROG8245, Machine Learning Programming
- **Professor** — Umer Abdullah
- **Assignment** — Lab 3, Embeddings, Clustering & Vectorization Workshop

## Overview

I used three Jane Austen novels to explore relationships between words in English literature. I trained CBOW, Skip-gram, and GloVe on the same prepared sentences and compared selected word pairs and nearest neighbors.

The workshop covers tokenization and text normalization, Word2Vec with CBOW and Skip-gram, and GloVe using word co-occurrence counts. The tutorial also shows how to group words with hierarchical clustering and display the groups in a dendrogram.

## Project files

| File | Purpose |
| --- | --- |
| `EmbeddingClusteringVectorizationWorkshop.ipynb` | Instructor tutorial, individual implementation, and saved results |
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
$env:PYTHONHASHSEED = "0"
code .
```

Use PowerShell with Conda available. Close existing VS Code windows before launching VS Code from this shell so the new process and kernel inherit `PYTHONHASHSEED`. In VS Code, install the Microsoft Python and Jupyter extensions, open `EmbeddingClusteringVectorizationWorkshop.ipynb`, and select **Python Environments → embeddings-workshop (Python 3.11.18)** from **Select Kernel**. Restart the kernel and choose **Run All** from the repository root. The first code cell downloads any missing NLTK resources into the ignored `nltk_data` folder. The first download needs internet access. Results can vary across software environments, and training time varies between runs.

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

I kept the novels separate, segmented each novel into sentences, and tokenized each sentence in word order. I lowercased the words and kept alphabetic tokens, including common words. The final vocabulary has **10,124** distinct words. Raw counts include the supplied headers and chapter labels. The first token count includes punctuation and other non-word tokens.

## Word2Vec

I trained two Gensim 4.3.3 models on the same 15,940 sentences. CBOW predicts a center word from its neighbors. Skip-gram predicts the neighbors from the center word. Each model used 50 dimensions, a window of up to five words on either side, a five-occurrence minimum, 20 epochs, one worker, and seed 42. Both used five negative samples with hierarchical softmax disabled, along with Gensim's frequent-word downsampling and dynamic window shrinking.

Each model kept 3,828 distinct words (37.81% of the original vocabulary), covering 347,493 of 358,485 token occurrences (96.93%). Both models ranked `companion` first for `friend`, while their first neighbors for `family` differed. These examples reflect contexts in the Austen novels.

## Corpus-trained GloVe

I trained an educational NumPy implementation of the weighted least-squares objective on the Austen corpus. It learns separate target and context vectors and biases from observed word pairs, then adds the two learned vectors for each word. Stanford provides its own C implementation. [Pennington, Socher, and Manning (2014), GloVe: Global Vectors for Word Representation](https://aclanthology.org/D14-1162/)

The model uses 50 dimensions, a five-occurrence minimum, a five-word window on either side, and inverse-distance counts. Training uses 20 shuffled epochs, AdaGrad, a learning rate of 0.05, batches of 512 pairs, seed 42, `x_max=100`, and `alpha=0.75`.

The sparse matrix has 3,828 rows and columns, 654,334 observed entries (4.4654% density), and a total weighted count of 1,391,919.83. The learned vectors have shape 3,828 × 50. Mean weighted squared error across the observed entries fell from 0.193289 to 0.017812, a 90.78% reduction. GloVe ranked `affection` first for `marriage`, and the dendrogram first joined `mother` and `sister`. The `money`–`wealth` cosine was −0.640, an example of how this small corpus can yield unexpected similarities.

The notebook shows a training-loss plot and a dendrogram for 12 unit-normalized GloVe vectors, using Ward linkage with Euclidean distance.

## Model comparison

| Word pair | CBOW | Skip-gram | GloVe |
| --- | ---: | ---: | ---: |
| love / marriage | 0.333 | 0.206 | 0.581 |
| happy / unhappy | 0.315 | 0.454 | 0.828 |
| friend / family | 0.408 | 0.369 | 0.781 |
| money / wealth | 0.340 | 0.471 | −0.640 |
| love / money | 0.257 | 0.326 | 0.696 |

Both Word2Vec models ranked `engagement` first for `marriage`, and GloVe ranked `affection` first. Some neighbors were less intuitive, including GloVe's first neighbor for `love`, `but`. The results are exploratory. Three novels from one author give a narrow view of English, and cosine similarity measures the direction of the vectors.

### Optional pretrained tutorial

The instructor's pretrained example skips itself when its file is missing. To run that example, download the Wikipedia 2014 + Gigaword 5 archive `glove.6B.zip` from Stanford. Extract `glove.6B.50d.txt` into a folder named `glove.6B.50d` under the repository root, then run the tutorial cells in order. The corpus-trained Austen section runs independently of this archive. [Stanford GloVe downloads](https://nlp.stanford.edu/projects/glove/)

## References

- [NLTK Book, Accessing Text Corpora and Lexical Resources](https://www.nltk.org/book/ch02.html)
- [NLTK dataset licenses](https://github.com/nltk/nltk_data/blob/gh-pages/DATASET-LICENSES.md#public-domain)
- [Gensim Word2Vec documentation](https://radimrehurek.com/gensim/models/word2vec.html)
- [Pennington, Socher, and Manning (2014), GloVe: Global Vectors for Word Representation](https://aclanthology.org/D14-1162/)
