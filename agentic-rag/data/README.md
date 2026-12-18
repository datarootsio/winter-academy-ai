# Candy Catalog & Pre-Built Vector Index

Dataset and pre-computed embeddings for **151,649 unique candies** derived from Open Food Facts.

## Files

| File | Rows | Size | Description |
| :--- | ---: | ---: | :--- |
| `candy.parquet` | 151,649 | 184 MB | Full deduplicated candy catalog (121 Open Food Facts columns). See `CANDY_DATA_DOCUMENTATION.md`. |
| `candy_embeddings.parquet` | 151,649 | 306 MB | Pre-computed 512-dim L2-normalized vectors generated with Ollama `embeddinggemma-2:270m`. Joins to `candy.parquet` on `code`. |
| `CANDY_DATA_DOCUMENTATION.md` | — | 22 KB | Full column dictionary for `candy.parquet`. |

### `candy_embeddings.parquet` Schema

- `code` (`VARCHAR`) — Product barcode (join key to `candy.parquet`)
- `product_name` (`VARCHAR`) — Extracted display product name
- `brands` (`VARCHAR`) — Brand name(s)
- `embedding_text` (`VARCHAR`) — Exact text card embedded (also usable for BM25/keyword hybrid search), formatted as `title: {product_name} | text: Brand / Type / Categories / Dietary / Allergens / Nutri-Score / Ingredients`
- `embedding` (`FLOAT[512]`) — 512-dim unit-normalized float32 vector (MRL-truncated from 768d)

---

## Participant Setup (Ollama)

To embed search queries with the **exact same model** used to build `candy_embeddings.parquet`:

```bash
ollama pull embeddinggemma-2:270m
```

- **Model:** `embeddinggemma-2:270m` (~378 MB)
- **Dimensions:** `512` (Matryoshka truncation, L2-normalized)
- **Query prefix:** `task: search result | query: <your query>`

---

## Quick Search Example (DuckDB + Ollama)

Loads all 151,649 vectors in <1s and runs exact cosine search in ~70ms:

```python
import json, urllib.request, duckdb

def embed_query(query: str) -> list[float]:
    payload = json.dumps({
        "model": "embeddinggemma-2:270m",
        "input": f"task: search result | query: {query}",
        "dimensions": 512,
        "truncate": True,
    }).encode()
    req = urllib.request.Request(
        "http://127.0.0.1:11434/api/embed",
        data=payload,
        headers={"Content-Type": "application/json"},
    )
    with urllib.request.urlopen(req) as resp:
        return json.loads(resp.read())["embeddings"][0]

con = duckdb.connect()
con.execute("""
    CREATE TABLE candy_embs AS
    SELECT code, product_name, brands, embedding_text, embedding::FLOAT[512] AS embedding
    FROM read_parquet('data/candy_embeddings.parquet')
""")

qvec = embed_query("vegan sour fruity gummies without gelatin")
results = con.execute("""
    SELECT code, product_name, brands,
           round(array_cosine_similarity(embedding, ?::FLOAT[512]), 4) AS score
    FROM candy_embs
    ORDER BY score DESC
    LIMIT 5
""", [qvec]).fetchall()
for row in results:
    print(row)
```
