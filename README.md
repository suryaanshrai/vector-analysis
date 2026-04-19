# Vector Analysis

Local notebook workflow for turning text reviews into clustered themes you can inspect instead of reading row by row.

The project uses:
- ChromaDB for local vector storage
- ONNX MiniLM, MPNet, and Nomic embedding tracks
- HDBSCAN for clustering
- Spotlight for interactive exploration

## What It Does

The notebook in [analyze.ipynb](d:/COde/vector-analysis/analyze.ipynb) loads the iPhone review dataset, prepares review text plus metadata, persists embeddings locally, clusters similar reviews, and summarizes the main themes.

## Quick Start

Requires Python 3.12+

```bash
uv sync
uv run jupyter notebook
```

Then open [analyze.ipynb](d:/COde/vector-analysis/analyze.ipynb) and run the cells.

## Data

Sample dataset: [iphone.csv](d:/COde/vector-analysis/iphone.csv)

Local vector store output: [review_analytics_db](d:/COde/vector-analysis/review_analytics_db)
