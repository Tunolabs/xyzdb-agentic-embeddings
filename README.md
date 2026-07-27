# xyzDB agentic benchmark — prebuilt embeddings

Prebuilt embeddings for the agentic benchmark in the xyzDB engine repository —
[`Tunolabs/xyzdb`](https://github.com/Tunolabs/xyzdb) (`benchmarks/agentic`) — so you can
run it without the slow (GPU-hungry) local embedding step. They are published as **release
assets** (not tracked files), so this repository stays tiny and downloads are unmetered.

## Contents (in the release assets)

| Asset | What it is |
|---|---|
| `cvec.npy` | 189,514 × 1024 `float32` — unique conversational-turn embeddings |
| `qvec.npy` | 500 × 1024 `float32` — query embeddings |
| `meta.json` | id maps only: per-turn `qid/sid/tidx/has_answer/vec_idx` and per-query `qid/qtype/gt/split`. **No source text.** |

These are **derived embeddings + id maps — they contain no verbatim LongMemEval text.**

## Provenance

- **Corpus:** LongMemEval-S (cleaned). Di Wu, Hongwei Wang, Wenhao Yu, Yuwei Zhang,
  Kai-Wei Chang, Dong Yu. *LongMemEval: Benchmarking Chat Assistants on Long-Term
  Interactive Memory.* ICLR 2025 — [arXiv:2410.10813](https://arxiv.org/abs/2410.10813) ·
  [github.com/xiaowu0162/LongMemEval](https://github.com/xiaowu0162/LongMemEval).
- **Embedder:** `BAAI/bge-large-en-v1.5` (1024-d, MIT), via `sentence-transformers`,
  `normalize_embeddings=True`, max sequence 256, seed 20260701. Queries carry the bge
  retrieval instruction prefix; passages do not.

## Download

```bash
BASE=https://github.com/Tunolabs/xyzdb-agentic-embeddings/releases/download/v1-lme-bge-large
mkdir -p corpora/lme
for f in cvec.npy qvec.npy meta.json; do curl -fL "$BASE/$f" -o "corpora/lme/$f"; done
```

Verify (sha256):

```
02264623434b93147a9236f842d619f0fb05cfa4205b5f6e332901050a53fa7a  cvec.npy
547bd823cb6892e4ebaa0f167c47b915bf853eec921e574f692b607dfafa6b58  qvec.npy
8020964230570976ad06ec8839ddecc31bdc8ea81f9d45f80a1c3a058ad2b8c9  meta.json
```

## Regenerating from source

You do not need these files — the benchmark in [`Tunolabs/xyzdb`](https://github.com/Tunolabs/xyzdb)
can rebuild identical-in-spirit embeddings from the public corpus (`fetch_corpus.sh` +
`build_lme.py`). Rebuilding pins
`sentence-transformers==5.1.2` (academic recall ~0.91); these prebuilt vectors were made
with an earlier embedder line (~0.96). The cross-engine comparison is fair either way,
because every engine loads the same vectors; the version only shifts the absolute recall.

## License

The embeddings are a derived artifact of LongMemEval (see their terms) produced with an
MIT-licensed model, published for benchmark reproduction. No LongMemEval source text is
included or redistributed here.
