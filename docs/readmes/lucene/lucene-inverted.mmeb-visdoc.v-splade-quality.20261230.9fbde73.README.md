# MMEB (Visual Document Retrieval): V-SPLADE Quality Indexes

The Lucene impact indexes for [V-SPLADE Quality](https://huggingface.co/naver/v-splade-quality/tree/99bdc93f42460e595b2fb1e78b96edd44e898441) were packaged on 2026/12/30 on `kraken` using Anserini 1.4.0 (commit [`9fbde73`](https://github.com/castorini/anserini/commit/9fbde734ed81348c40ebe10153d4ecf7b491ad4b)).
The following equivalent indexing commands assume one directory of precomputed `JsonVectorCollection` files per dataset (e.g., `VisRAG_ChartQA`).
Terms use the format `t<vocabulary-ID>`. Positive weights are multiplied by 100, rounded to the nearest integer (ties to even), and clamped to a minimum of 1.

```bash
#!/bin/bash

ENCODE_DIR="/path/to/mmeb-visdoc/v-splade-quality"
INDEX_DIR="indexes"
COMMIT_HASH="9fbde73"
DATE="20261230"

mkdir -p "${INDEX_DIR}"

for input in "${ENCODE_DIR}"/*/; do
  dataset=$(basename "${input}")
  python -m pyserini.index.lucene \
    --collection JsonVectorCollection \
    --input "${input}" \
    --index "${INDEX_DIR}/lucene-inverted.mmeb-visdoc-${dataset}.v-splade-quality.${DATE}.${COMMIT_HASH}" \
    --generator DefaultLuceneDocumentGenerator \
    --threads 16 \
    --impact \
    --pretokenized \
    --optimize || {
      echo "Error indexing ${dataset}"
      exit 1
    }
done
```
