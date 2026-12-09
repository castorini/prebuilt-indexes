# BEIR (v1.0.0): SPARSEUP-v2 Lucene impact indexes

SPARSEUP-v2 produces **floating-point document vectors**.
These Lucene indexes store the vectors as **scale-16 integer impacts**.

## Source and build

- Model: [Linkup-Platform/linkup-sparseup-embed-v2](https://huggingface.co/Linkup-Platform/linkup-sparseup-embed-v2/tree/7165075edb8c7e5e6d1125aa8a6a753d3c50c5d8), revision `7165075`.
- Our preprocessing: encode with native BF16 using the default document prompt and length limit, without additional top-k pruning. Map each output dimension to a term named `v<dimension>`, convert weights with float32 `np.rint(weight * 16)`, and remove zeros. This conversion is performed before indexing, not by the model.
- Archive date: **2026-12-09**.
- Python 3.13.9, Java 21, Pyserini 2.5.0, Anserini [**2.4.0**](https://github.com/castorini/anserini/releases/tag/anserini-2.4.0), Lucene **10.5.0**.
- Exact build JAR SHA-256: `f08cb2f36401899e59288620328a5f258b990bf9488ed11134ab4434633d7d90`.

Equivalent indexing command (paths are illustrative). The input directory contains the converted document vectors as `JsonVectorCollection` JSONL.

```bash
java --add-modules=jdk.incubator.vector -Xmx24g \
  -cp /path/to/anserini-2.4.0-fatjar.jar io.anserini.index.IndexCollection \
  -collection JsonVectorCollection -input /path/to/converted-corpus \
  -index /path/to/index -generator DefaultLuceneDocumentGenerator \
  -threads 16 -impact -pretokenized -optimize
```

## Packaging and verification

Target directory: `lucene-inverted/sparseup-v2/` in
[`castorini/prebuilt-indexes-beir`](https://huggingface.co/datasets/castorini/prebuilt-indexes-beir).

```bash
sha256sum -c SHA256SUMS
md5sum -c MD5SUMS
```

## Scope

This release covers **29 BEIR subcollections**: 17 standalone collections and 12 CQADupStack subsets. The [MS MARCO V1 Passage index](https://huggingface.co/datasets/castorini/prebuilt-indexes-msmarco-v1/tree/7c4452e7c02cc0c76ec6e0fd10729a14a937958c/passage/original/lucene-inverted/sparseup-v2) is hosted separately.

| Collection               | Documents | Archive MiB |
| ------------------------ | --------: | ----------: |
| arguana                  |     8,674 |         4.8 |
| bioasq                   | 14,914,603 |      6729.4 |
| climate-fever            | 5,416,593 |      1465.7 |
| cqadupstack-android      |    22,998 |         7.5 |
| cqadupstack-english      |    40,221 |        13.0 |
| cqadupstack-gaming       |    45,301 |        15.5 |
| cqadupstack-gis          |    37,637 |        12.6 |
| cqadupstack-mathematica  |    16,705 |         6.5 |
| cqadupstack-physics      |    38,316 |        13.6 |
| cqadupstack-programmers  |    32,176 |        12.6 |
| cqadupstack-stats        |    42,269 |        15.2 |
| cqadupstack-tex          |    68,184 |        24.2 |
| cqadupstack-unix         |    47,382 |        16.5 |
| cqadupstack-webmasters   |    17,405 |         6.1 |
| cqadupstack-wordpress    |    48,605 |        15.3 |
| dbpedia-entity           | 4,635,922 |      1668.6 |
| fever                    | 5,416,568 |      1466.7 |
| fiqa                     |    57,638 |        20.8 |
| hotpotqa                 | 5,233,329 |      1659.3 |
| nfcorpus                 |     3,633 |         2.0 |
| nq                       | 2,681,468 |      1243.9 |
| quora                    |   522,931 |        78.0 |
| robust04                 |   528,155 |       420.9 |
| scidocs                  |    25,657 |        14.3 |
| scifact                  |     5,183 |         2.8 |
| signal1m                 | 2,866,316 |       775.6 |
| trec-covid               |   171,332 |        76.2 |
| trec-news                |   594,977 |       511.0 |
| webis-touche2020         |   382,545 |       178.5 |

## Original source

- [BEIR archive documentation](https://huggingface.co/datasets/castorini/prebuilt-indexes-beir/blob/e3a4397c6a6495a9d2ec99a6a9a27cd85e0e2b5d/lucene-inverted/sparseup-v2/README.md)
- [MS MARCO V1 Passage archive documentation](https://huggingface.co/datasets/castorini/prebuilt-indexes-msmarco-v1/blob/7c4452e7c02cc0c76ec6e0fd10729a14a937958c/passage/original/lucene-inverted/sparseup-v2/README.md)
