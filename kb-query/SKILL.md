---
name: kb-query
description: >-
  Query the local Obsidian knowledge base using PageIndex RAG, full-text search,
  and backlink traversal. Returns grounded answers with source citations.
  Use when you need to find, read, or search notes in the knowledge base.
  Not for general web search or non-KB questions.
category: analysis
trigger: >
  When the user asks about topics in the knowledge base, wants to search notes,
  find related concepts, or get grounded answers from the vault.
---

# Knowledge Base Query

Query the Obsidian-based knowledge base at `/root/agent/knowledge-base/`.

## When to use

- User asks a question that should be answered from the knowledge base
- User wants to search for notes by keyword, tag, or phrase
- User wants to find related concepts via wikilinks / backlinks
- User wants to explore the knowledge graph around a topic

## Code location

```
/root/agent/knowledge-base/
├── vault_lib/
│   ├── vault_ops.py      # VaultOps — CRUD, wikilinks, backlinks, graph
│   ├── page_index.py     # PageIndex — reasoning-based RAG (no vector DB)
│   └── git_sync.py       # GitSync — version control
├── search/
│   ├── engine.py         # SearchEngine — AND/OR/phrase/regex search
│   └── indexer.py        # Indexer — inverted index, TF-IDF
└── graph/
    ├── builder.py        # KnowledgeGraph — PageRank, clustering, paths
    └── export.py         # Mermaid / D3.js / DOT export
```

## Operations

### 1. Simple keyword search

```python
import sys; sys.path.insert(0, '/root/agent/knowledge-base')
from search.engine import SearchEngine

engine = SearchEngine('/root/agent/knowledge-base/vault')
engine.index()
results = engine.search("transformer attention")
# Returns list of {path, title, score, matches}
```

### 2. PageIndex RAG query (recommended for answering questions)

```python
import sys; sys.path.insert(0, '/root/agent/knowledge-base')
from vault_lib.page_index import PageIndex

idx = PageIndex('/root/agent/knowledge-base/vault')
idx.build_index()

# Keyword search
results = idx.search("reinforcement learning", mode="keyword", limit=10)

# Tag search
results = idx.search("#machine-learning", mode="tag", limit=10)

# Full-text search
results = idx.search("neural network architecture", mode="fulltext", limit=10)

# Expand context via wikilink traversal
expanded = idx.expand_context("transformer-attention", depth=2)
```

### 3. Read a specific note

```python
from vault_lib.vault_ops import VaultOps
vault = VaultOps('/root/agent/knowledge-base/vault')
note = vault.read_note("02-notes/transformer-attention.md")
# Returns {frontmatter: dict, body: str, path: str}
```

### 4. Backlinks and graph traversal

```python
vault = VaultOps('/root/agent/knowledge-base/vault')

# Get all backlinks to a note
backlinks = vault.get_backlinks("02-notes/transformer-attention.md")

# Build full knowledge graph
from graph.builder import KnowledgeGraph
kg = KnowledgeGraph(vault_path='/root/agent/knowledge-base/vault')
graph = kg.build_graph()
# graph.nodes, graph.edges, graph.pagerank, graph.clusters
```

### 5. Export graph visualization

```python
from graph.export import export_mermaid, export_d3, export_dot
mermaid_str = export_mermaid(graph)
```

## Output format

When answering a question from the KB:
1. Cite source notes inline: `[[note-name]]`
2. If the KB lacks sufficient material, say so explicitly
3. Suggest what to ingest next if the answer is incomplete
4. For graph queries, include a Mermaid diagram when helpful
