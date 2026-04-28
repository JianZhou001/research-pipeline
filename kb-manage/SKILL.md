---
name: kb-manage
description: >-
  Manage the local Obsidian knowledge base — ingest content, structure notes,
  run lint checks, detect contradictions, and sync with Git. Use when adding
  new material to the KB, reorganizing the vault, or performing maintenance.
  Not for querying or searching (use kb-query instead).
category: workflow
trigger: >
  When the user wants to add content to the knowledge base, restructure notes,
  run health checks, detect contradictions, or commit changes.
---

# Knowledge Base Management

Ingest, structure, lint, and maintain the Obsidian knowledge base at `/root/agent/knowledge-base/`.

## When to use

- User wants to add a paper, article, URL, or note to the KB
- User wants to create atomic notes, summaries, or MOCs
- User wants to run lint checks or detect contradictions
- User wants to commit/sync KB changes via Git

## Code location

```
/root/agent/knowledge-base/
├── vault/
│   ├── 00-inbox/        # Raw incoming notes
│   ├── 01-sources/      # Source material
│   ├── 02-notes/        # Atomic notes (Zettelkasten)
│   ├── 03-summaries/    # Summary notes
│   ├── 04-mocs/         # Maps of Content
│   ├── 05-templates/    # Note templates
│   ├── 06-attachments/  # Files, images, PDFs
│   ├── 07-archive/      # Archived notes
│   └── 08-daily/        # Daily notes
├── agents/
│   ├── ingest/agent.py     # IngestAgent — import content
│   ├── structure/agent.py  # StructureAgent — create atomic notes, MOCs
│   ├── contradiction/agent.py  # ContradictionAgent — detect conflicts
│   └── lint/agent.py       # LintAgent — 7 health-check rules
├── vault_lib/
│   ├── vault_ops.py      # VaultOps — CRUD, wikilinks, frontmatter
│   ├── git_sync.py       # GitSync — commit, diff, rollback, sync
│   └── page_index.py     # PageIndex — rebuild index after changes
```

## Operations

### 1. Ingest content

```python
import sys; sys.path.insert(0, '/root/agent/knowledge-base')
from agents.ingest.agent import IngestAgent

agent = IngestAgent('/root/agent/knowledge-base/vault')

# Import text content
result = agent.import_text(
    content="Paper abstract and key findings...",
    title="Attention Is All You Need",
    tags=["deep-learning", "transformer"],
    source="url:https://arxiv.org/abs/1706.03762"
)

# Import from file
result = agent.import_file("/path/to/paper.pdf")

# Import from URL (extracts text)
result = agent.import_url("https://arxiv.org/abs/1706.03762")

# Batch import
results = agent.batch_import([
    {"content": "...", "title": "Note 1"},
    {"content": "...", "title": "Note 2"},
])
```

### 2. Structure notes

```python
from agents.structure.agent import StructureAgent

agent = StructureAgent('/root/agent/knowledge-base/vault')

# Create atomic note from a source
result = agent.create_atomic_note(
    source_path="01-sources/attention-paper.md",
    title="Self-Attention Mechanism",
    tags=["mechanism", "transformer"]
)

# Create summary note
result = agent.create_summary(
    source_path="01-sources/attention-paper.md",
    key_points=["Point 1", "Point 2"]
)

# Create MOC (Map of Content)
result = agent.create_moc(
    title="Deep Learning",
    child_notes=["02-notes/self-attention.md", "02-notes/transformer.md"],
    overview="Overview of deep learning concepts"
)

# Suggest links between notes
suggestions = agent.suggest_links("02-notes/self-attention.md")
```

### 3. Run lint checks

```python
from agents.lint.agent import LintAgent

agent = LintAgent('/root/agent/knowledge-base/vault')

# Run all 7 lint rules
report = agent.lint_all()
# report = {total_notes: N, issues: [{rule, severity, path, message, auto_fixable}]}

# Run specific rule
result = agent.lint_rule("frontmatter-required")

# Auto-fix fixable issues
fixed = agent.auto_fix(report)
```

Lint rules:
1. `frontmatter-required` — Every note must have YAML frontmatter
2. `tag-format` — Tags must be lowercase with hyphens
3. `broken-links` — Wikilinks must point to existing notes
4. `orphan-notes` — Notes should have at least one inbound link
5. `title-match` — Filename must match title in frontmatter
6. `empty-sections` — No sections with no content
7. `date-format` — Dates must be ISO 8601

### 4. Detect contradictions

```python
from agents.contradiction.agent import ContradictionAgent

agent = ContradictionAgent('/root/agent/knowledge-base/vault')
conflicts = agent.detect_contradictions()
# Returns [{type, note_a, note_b, field, value_a, value_b, confidence}]

# Resolve a contradiction
agent.resolve(conflict_id="...", resolution="Note A is correct because...")
```

### 5. Git sync

```python
from vault_lib.git_sync import GitSync

git = GitSync('/root/agent/knowledge-base')

# Auto-commit all changes
git.auto_commit(message="Ingest 3 new papers on transformers")

# View history
log = git.log(limit=10)

# Diff
diff = git.diff()

# Rollback
git.rollback(commit_hash="abc123")
```

### 6. Rebuild PageIndex after changes

```python
from vault_lib.page_index import PageIndex

idx = PageIndex('/root/agent/knowledge-base/vault')
idx.build_index()  # Rebuilds .PageIndex.json
```

## Workflow: After ingestion

After adding content, always:
1. Structure the ingested note into atomic notes
2. Update/create relevant MOCs
3. Rebuild the PageIndex
4. Run a lint check
5. Git commit the changes
