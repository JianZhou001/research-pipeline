---
name: research-pipeline
description: >-
  Run academic research workflows — plan, survey literature, generate hypotheses,
  design experiments, write papers, and review. Supports full end-to-end pipeline
  or individual stages. Integrates with the Knowledge Base via kb_ops duck typing.
  Use when conducting systematic research, literature review, or paper writing.
category: workflow
trigger: >
  When the user wants to conduct research on a topic, run a literature survey,
  generate hypotheses, write a paper, or execute the full research pipeline.
---

# Research Pipeline

End-to-end academic research workflow at `/root/agent/research-workflow/`.

Seven stages: Planning → Literature Survey → Hypothesis → Experiment Design →
Experiment Execution → Paper Writing → Review.

## When to use

- User wants to research a topic systematically
- User wants a literature survey on a domain
- User wants to generate research hypotheses
- User wants to write or review an academic paper
- User wants to run the full pipeline from topic to final paper

## Code location

```
/root/agent/research-workflow/
├── core/
│   ├── base.py              # ResearchContext, Artifact, StageResult
│   ├── planner/planner.py   # ResearchPlanner
│   ├── survey/
│   │   ├── survey.py        # Survey (core logic)
│   │   └── survey_agent.py  # LiteratureSurvey (agent wrapper)
│   ├── hypothesis/
│   │   ├── generator.py     # HypothesisGenerator
│   │   └── hypothesis_agent.py
│   ├── experiment/
│   │   ├── designer.py      # ExperimentDesigner
│   │   └── runner.py        # ExperimentRunner
│   ├── writer/
│   │   ├── writer.py        # Writer (base)
│   │   └── paper_writer.py  # PaperWriter (section generation)
│   ├── reviewer/
│   │   ├── reviewer.py      # Reviewer (core logic)
│   │   └── reviewer_agent.py
│   └── citation/
│       └── citation_manager.py  # CitationManager
├── workflows/
│   ├── full_pipeline.py     # ResearchPipeline — 7-stage orchestration
│   └── iterative_pipeline.py # IterativePipeline — review→revise loop
└── templates/               # LaTeX templates (NeurIPS, ICLR, ACL, Generic)
```

## Operations

### 1. Full pipeline (topic → paper)

```python
import sys; sys.path.insert(0, '/root/agent/research-workflow')
from workflows.full_pipeline import ResearchPipeline

# Optional: connect to knowledge base for literature grounding
import sys; sys.path.insert(0, '/root/agent/knowledge-base')
from vault_lib.vault_ops import VaultOps
kb_ops = VaultOps('/root/agent/knowledge-base/vault')

pipeline = ResearchPipeline(
    work_dir='/tmp/research-output',
    config={"max_papers": 20, "review_rounds": 2},
    kb_ops=kb_ops  # Optional KB integration
)

# Run full pipeline (dry_run=True returns context without LLM calls)
context = pipeline.run(topic="Efficient Attention Mechanisms", dry_run=True)

# Run with all stages
result = pipeline.run_full_pipeline(
    domain="Computer Science",
    topic="Efficient Attention Mechanisms in Transformers",
    constraints="Focus on linear complexity methods",
    goals=["Survey existing methods", "Propose improvements"]
)
# Returns {stage: StageResult} for all 7 stages
```

### 2. Individual stages

```python
from core.base import ResearchContext, WorkflowContext
from pathlib import Path

# Setup shared context
wf_ctx = WorkflowContext(work_dir=Path('/tmp/research-output'))

# --- Planning ---
from core.planner.planner import ResearchPlanner
planner = ResearchPlanner(wf_ctx)
plan = planner.create_plan(
    topic="Efficient Attention Mechanisms",
    constraints="Linear complexity",
    goals=["Survey", "Propose"]
)

# --- Literature Survey ---
from core.survey.survey_agent import LiteratureSurvey
survey = LiteratureSurvey(wf_ctx)
papers = survey.search_papers("linear attention transformers", max_results=20)
summary = survey.summarize_findings()

# --- Hypothesis Generation ---
from core.hypothesis.hypothesis_agent import HypothesisGenerator
hyp_gen = HypothesisGenerator(wf_ctx)
hypotheses = hyp_gen.generate_hypotheses(
    plan=plan,
    survey_results=summary
)

# --- Experiment Design ---
from core.experiment.designer import ExperimentDesigner
designer = ExperimentDesigner(wf_ctx)
design = designer.design(hypotheses=hypotheses)

# --- Experiment Execution ---
from core.experiment.runner import ExperimentRunner
runner = ExperimentRunner(wf_ctx)
results = runner.run(design)

# --- Paper Writing ---
from core.writer.paper_writer import PaperWriter
writer = PaperWriter(wf_ctx)
outline = writer.generate_outline(topic="Efficient Attention", research_data=results)
draft = writer.write_section("introduction", outline=outline, data=results)
full_paper = writer.compile_paper()

# --- Review ---
from core.reviewer.reviewer_agent import ReviewerAgent
reviewer = ReviewerAgent(wf_ctx)
review = reviewer.review(full_paper)
```

### 3. Iterative pipeline (review → revise loop)

```python
from workflows.iterative_pipeline import IterativePipeline

iter_pipe = IterativePipeline(
    work_dir='/tmp/research-output',
    kb_ops=kb_ops,
    max_iterations=3  # Revise up to 3 times
)
result = iter_pipe.run(topic="Efficient Attention Mechanisms")
```

### 4. Citation management

```python
from core.citation.citation_manager import CitationManager
cm = CitationManager()

# Add citation
cm.add_citation({
    "key": "vaswani2017attention",
    "title": "Attention Is All You Need",
    "authors": ["Vaswani, A.", "et al."],
    "year": 2017,
    "venue": "NeurIPS"
})

# Generate bibliography
bib = cm.generate_bibliography(format="bibtex")

# Cite in text
text = cm.cite("vaswani2017attention", style="apa")
```

### 5. Templates

LaTeX templates available for:
- **NeurIPS** — `templates/neurips/`
- **ICLR** — `templates/iclr/`
- **ACL** — `templates/acl/`
- **Generic** — `templates/generic/`

## KB Integration

The pipeline accepts an optional `kb_ops` object (duck-typed). When provided:
- Literature survey pulls from the KB's existing notes
- Hypothesis generation is grounded in KB knowledge
- Paper writing cites KB sources
- Results are ingested back into the KB

```python
# Duck typing — any object with these methods works:
kb_ops.read_note(path)        # → {frontmatter, body, path}
kb_ops.search_notes(query)    # → [{path, title, score}]
kb_ops.get_backlinks(path)    # → [path, ...]
kb_ops.list_notes()           # → [path, ...]
```

## Output format

- Research context and all artifacts saved to `work_dir/`
- Paper draft as Markdown with optional LaTeX compilation
- Review report with scores and improvement suggestions
- Bibliography as BibTeX
