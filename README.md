# Retrieval Design Choices for Domain RAG Chatbots

## Research Project

**Title:** Retrieval Design Choices for Domain RAG Chatbots: A Systematic Study of Chunking, Embedding Models and Vector Stores on ROS 2 Documentation.

This repository contains the Google Colab implementation, ROS 2 documentation corpus, evaluation benchmark, processed chunks, embeddings, retrieval results, evaluation audits and figures.

## Research Scope

- Corpus: 100 ROS 2 documentation pages.
- Evaluation benchmark: 25 questions.
- Chunking: Fixed, Recursive, Structure-aware and Heading-aware.
- Dense embedding models: MiniLM and BGE-small.
- Retrieval approaches: BM25, NumPy and FAISS.
- Evaluation: Recall@1, Recall@5, MRR, Precision@5 and retrieval latency.

## Verified Experimental Results

### Original BGE baseline

| Strategy | Recall@1 | Recall@5 | MRR |
|---|---:|---:|---:|
| Fixed | 0.60 | 0.84 | 0.6813 |
| Recursive | 0.56 | 0.84 | 0.6480 |
| Structure-aware | 0.48 | 0.68 | 0.5547 |

### Same-run Fixed versus Heading-aware comparison

Source: `results/step3_heading_bge_comparison.csv`, max aggregation.

| Strategy | Recall@1 | Recall@5 | MRR | Latency (ms) |
|---|---:|---:|---:|---:|
| Fixed | 0.60 | 0.84 | 0.6950 | 148.2694 |
| Heading-aware | 0.68 | 0.84 | 0.7600 | 498.4502 |

These are separate evaluation records. The original baseline MRR must not be mixed with the same-run comparison MRR.

Heading-aware retrieval obtained higher Recall@1 and MRR in this comparison, with higher measured retrieval latency. This result does not establish improved answer quality.

### Other comparisons

The complete 15-configuration comparison is preserved in:
- `results/final_retrieval_comparison.csv`
- `results/combined_retrieval_results.csv`

### Timing distinction

`results/step8_synthetic_retrieval_timing.csv` contains synthetic scoring and ranking timing measurements. These must not be conflated with the Step 3 retrieval latency measurements.

## Answer Quality and Limitations

Human evaluation is incomplete.

- Answer correctness: 0 of 25 evaluated.
- Answer completeness: 0 of 25 evaluated.
- Citation support: 0 of 25 evaluated.
- Evidence relevance: 0 of 75 evaluated.
- Evidence support: 0 of 75 evaluated.

Step 10 lexical sentence recovery is retained as an evidence-recovery audit. It is not evidence of improved RAG answer quality.

No human-evaluation improvement or answer-quality improvement is claimed.

## Repository Structure

- `ROS2_Domain_RAG_Research.ipynb`: Original Colab notebook.
- `data/raw/`: Original corpus.
- `data/evaluation/`: Evaluation questions and benchmark.
- `data/processed/`: Chunking outputs and audits.
- `embeddings/`: Embedding arrays and metadata.
- `cache/`: Cached embedding files.
- `results/`: Experimental results and evaluation audits.
- `figures/`: Existing result visualizations.
- `models/`: Existing model directory.
- `application/`: Existing application directory.

Original experiment files are preserved.

## Execution Environment

The project was developed in Google Colab using a CPU-first workflow.

The original notebook is included. Its cells and outputs are preserved. A fresh-runtime reproduction has not yet been independently verified. Package versions and runtime dependencies should be checked before claiming exact reproducibility.

## Data and Documentation

The corpus consists of ROS 2 documentation pages. The source URLs are retained in the corpus records.

ROS 2 documentation:
https://docs.ros.org/en/humble/

## GitHub Repository

The public GitHub repository is available at:
https://github.com/sureshsaripalle2004/ROS2-Domain-RAG-Retrieval-Study

## Research Integrity

All reported numerical results should be traced to their corresponding CSV files. Separate experimental runs and timing protocols must remain distinguishable. Incomplete human evaluation must be reported transparently.
