# MMEB (Visual Document Retrieval): V-SPLADE Efficient Indexes

The Lucene impact indexes for [V-SPLADE Efficient](https://huggingface.co/naver/v-splade-efficient/tree/ab0c2260c6d78bcb7d05076a9407a71f55d57eb1) were packaged on 2026/12/30 on `kraken` using Anserini 1.4.0 (commit [`9fbde73`](https://github.com/castorini/anserini/commit/9fbde734ed81348c40ebe10153d4ecf7b491ad4b)).
The following equivalent indexing commands assume one directory of precomputed `JsonVectorCollection` files per dataset (e.g., `VisRAG_ChartQA`).
Terms use the format `t<vocabulary-ID>`. Positive weights are multiplied by 100, rounded to the nearest integer (ties to even), and clamped to a minimum of 1.

```bash
#!/bin/bash

ENCODE_DIR="/path/to/mmeb-visdoc/v-splade-efficient"
INDEX_DIR="indexes"
COMMIT_HASH="9fbde73"
DATE="20261230"

mkdir -p "${INDEX_DIR}"

for input in "${ENCODE_DIR}"/*/; do
  dataset=$(basename "${input}")
  python -m pyserini.index.lucene \
    --collection JsonVectorCollection \
    --input "${input}" \
    --index "${INDEX_DIR}/lucene-inverted.mmeb-visdoc-${dataset}.v-splade-efficient.${DATE}.${COMMIT_HASH}" \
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
