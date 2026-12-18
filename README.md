# Winter Academy: agentic AI

| Folder | Session | Contents |
|---|---|---|
| `agentic-ai/` | Morning: Claude Code | `exercises.md` and `data/` (195 countries, 69 indicators, history 2000–2025; see `data/README.md`) |
| `agentic-rag/` | Afternoon: agentic RAG | `data/`: candy catalog docs. The parquet files are downloaded separately (below). |

## Get the candy data

The two parquet files (490 MB together) are too large for git, so they're attached to the
[`data-v1` release](https://github.com/datarootsio/winter-academy-ai/releases/tag/data-v1):

```bash
gh release download data-v1 -R datarootsio/winter-academy-ai -D agentic-rag/data
```

Or download them from the release page into `agentic-rag/data/`.

| File | Size | What it is |
|---|---|---|
| `candy.parquet` | 184 MB | Full catalog: 151,649 candies, 121 Open Food Facts columns (allergens, traces, categories, Nutri-Score, ingredients...) |
| `candy_embeddings.parquet` | 306 MB | Search index: `code`, `product_name`, `brands`, `embedding_text` and a 512-dim `embedding`. Joins to `candy.parquet` on `code`. |

`candy_embeddings.parquet` alone is enough for hybrid search: `embedding` for semantic search and
`embedding_text` for BM25. Add `candy.parquet` when you need structured filters such as allergen tags.
See `agentic-rag/data/README.md` for the Ollama setup and a DuckDB example.

## A note on Claude Code

`CLAUDE.md` and `.claude/settings.json` tell Claude Code not to open `agentic-ai/exercises.md`.
Read the exercises yourself, then decide what to ask Claude.
