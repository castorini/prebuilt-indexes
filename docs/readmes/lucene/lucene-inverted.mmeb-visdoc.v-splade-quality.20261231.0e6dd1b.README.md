# MMEB (Visual Document Retrieval): V-SPLADE Quality Indexes

The Lucene impact indexes for [V-SPLADE Quality](https://huggingface.co/naver/v-splade-quality/tree/99bdc93f42460e595b2fb1e78b96edd44e898441) were rebuilt on 2026/12/31 on `kraken` using Anserini 2.4.0 (commit [`0e6dd1b`](https://github.com/castorini/anserini/commit/0e6dd1b52af7be74e73d0ac26ea59310988b9ee0)).
We exported the page IDs and integer term weights from the [previous indexes](https://huggingface.co/datasets/castorini/prebuilt-indexes-mmeb/tree/6312781baf64c4041a7fa94994e5fbae603e9ebb/lucene-inverted/v-splade-quality) to `JsonVectorCollection` files, one per dataset.
The `t<vocabulary-ID>` terms and their integer weights were preserved without re-encoding or re-quantization.

The following commands index the exported vectors:

```bash
#!/bin/bash

ENCODE_DIR="vectors/v-splade-quality"
INDEX_DIR="indexes"
COMMIT_HASH="0e6dd1b"
DATE="20261231"

mkdir -p "${INDEX_DIR}"

for input in "${ENCODE_DIR}"/*/; do
  dataset=$(basename "${input}")
  python -m pyserini.index.lucene \
    --collection JsonVectorCollection \
    --input "${input}" \
    --index "${INDEX_DIR}/lucene-inverted.mmeb-visdoc-${dataset}.v-splade-quality.${DATE}.${COMMIT_HASH}" \
    --generator DefaultLuceneDocumentGenerator \
    --threads 1 \
    --impact \
    --pretokenized \
    --optimize || {
      echo "Error indexing ${dataset}"
      exit 1
    }
done
```
