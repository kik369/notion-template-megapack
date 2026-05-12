# Research Engine — Paper Database + Notes + Findings Tracker

## Purpose
A personal research management system for academics, grad students, PhD candidates, and independent researchers. Catalog papers, extract key findings, link notes to sources, track your reading pipeline, and build a searchable knowledge base over time. Replaces scattered Zotero libraries, folder-based PDF collections, and disjointed note-taking.

---

## Properties (15 total)

| # | Property Name | Type | Description |
|---|--------------|------|-------------|
| 1 | **Paper Title** | Text | Full title of the paper |
| 2 | **Authors** | Text | Comma-separated list of author names |
| 3 | **Year** | Number | Publication year |
| 4 | **Venue** | Select | Conference / Journal / Preprint (arXiv) / Book / Thesis / Report |
| 5 | **Publication Name** | Text | Journal name, conference abbreviation, or arXiv ID |
| 6 | **Status** | Select | To Read / Reading / Summarized / Critiqued / Cited / Archived |
| 7 | **Research Area** | Multi-Select | NLP / Computer Vision / Reinforcement Learning / Systems / Theory / Neuroscience / Economics / Sociology / Biomed / Physics |
| 8 | **Key Finding** | Text (Long) | 1-3 sentence summary of the core contribution |
| 9 | **My Notes** | Text (Long) | Your observations, questions, critiques, cross-links |
| 10 | **Tags** | Multi-Select | Foundational / Landmark / Reproducibility / Negative Result / Survey / Open Problem / Implementation Available |
| 11 | **Reading Date** | Date | When you read or plan to read this paper |
| 12 | **PDF Link** | URL | Link to the PDF on arXiv, OpenReview, or institutional repo |
| 13 | **Citation Count** | Number | Number of citations (from Semantic Scholar or Google Scholar) |
| 14 | **Personal Rating** | Number | Your rating 1-5 |
| 15 | **Related Papers** | Relation | Link to other papers in the database (many-to-many) |

---

## Linked Databases

### Findings Database
| # | Property Name | Type | Description |
|---|--------------|------|-------------|
| 1 | **Finding** | Text | One discrete finding or claim |
| 2 | **Source Paper** | Relation | Belongs to Paper |
| 3 | **Evidence Level** | Select | Theoretical Proof / Empirical (Large-N) / Empirical (Small-N) / Anecdotal / Speculative |
| 4 | **Contradicted By** | Relation | Link to other findings that contradict this one |
| 5 | **Applied In** | Relation | Link to projects or experiments that used this finding |

### Experiments / Projects Database
| # | Property Name | Type | Description |
|---|--------------|------|-------------|
| 1 | **Project Name** | Text | Your experiment or project name |
| 2 | **Based On Papers** | Relation | Links to papers that inspired or informed this project |
| 3 | **Status** | Select | Planning / Active / Analyzing / Published |
| 4 | **Results** | Text (Long) | What happened |

---

## Views (4)

### 1. Table View — "Paper Catalog"
Columns: Paper Title → Authors → Year → Venue → Status → Research Area → Reading Date → Personal Rating → Citation Count
- Sort by: Year (descending)
- Filter: Status is not Archived

### 2. Board View — "Reading Pipeline"
Group by: Status
- **To Read** — Queue of papers you intend to read
- **Reading** — Currently active
- **Summarized** — Read and summarized key findings
- **Critiqued** — Deep read with critical analysis
- **Cited** — You have cited this in your own work
- **Archived** — Read but not relevant to current work

### 3. Calendar View — "Reading Schedule"
Date field: Reading Date
Color by: Research Area
- NLP → Blue
- Computer Vision → Green
- Reinforcement Learning → Orange
- Systems → Purple
- Theory → Red

### 4. Gallery View — "Paper Cards"
Card layout: Paper Title (title) → Authors → Year badge → Research Area tags → Personal Rating (stars) → Status badge → Key Finding snippet (truncated to 2 lines)
- Sort by: Personal Rating descending
- Filter: Status is Summarized OR Status is Critiqued (shows only completed reads)

---

## Example Data Rows

### Row 1 — Foundational NLP Paper
| Field | Value |
|-------|-------|
| Paper Title | Attention Is All You Need |
| Authors | Vaswani et al. |
| Year | 2017 |
| Venue | Conference (NeurIPS) |
| Publication Name | NeurIPS 2017 |
| Status | Critiqued |
| Research Area | NLP |
| Key Finding | The Transformer architecture eliminates recurrence entirely using self-attention mechanisms, achieving superior translation quality with significantly less training time. |
| My Notes | Fundamentally changed the field. The multi-head attention visualization is still underrated. Question: is position encoding via sinusoidal functions still optimal vs learned? |
| Tags | Foundational, Landmark |
| Reading Date | 2026-01-15 |
| PDF Link | https://arxiv.org/abs/1706.03762 |
| Citation Count | 120000+ |
| Personal Rating | 5 |
| Related Papers | → BERT → GPT-3 → T5 |

### Row 2 — Recent RL Paper (Reading)
| Field | Value |
|-------|-------|
| Paper Title | Open R1: A Fully Open Reproduction of DeepSeek-R1 |
| Authors | Hugging Face Research Team |
| Year | 2026 |
| Venue | Preprint (arXiv) |
| Publication Name | arXiv:2603.XXXXX |
| Status | Reading |
| Research Area | Reinforcement Learning |
| Key Finding | Reproduction of DeepSeek-R1's reinforcement learning pipeline using fully open models and datasets, achieving 95% of the original's math reasoning performance. |
| My Notes | Interesting for my thesis chapter on open-source reasoning models. Need to check the reward model section — they claim it's simpler than DeepSeek's. |
| Tags | Implementation Available, Reproducibility |
| Reading Date | 2026-05-10 |
| PDF Link | https://arxiv.org/abs/2603.xxxxx |
| Citation Count | 45 |
| Personal Rating | — |
| Related Papers | → DeepSeek-R1 → GRPO paper |

### Row 3 — Biomed Paper (To Read)
| Field | Value |
|-------|-------|
| Paper Title | AlphaFold 3: Accurate Structure Prediction Across the Proteome |
| Authors | Jumper, Hassabis et al. |
| Year | 2025 |
| Venue | Journal (Nature) |
| Publication Name | Nature 638, 126-135 |
| Status | To Read |
| Research Area | Biomed |
| Key Finding | AlphaFold 3 extends protein structure prediction to include nucleic acids, small molecules, and post-translational modifications with state-of-the-art accuracy. |
| My Notes | — |
| Tags | Foundational, Landmark |
| Reading Date | 2026-05-20 |
| PDF Link | https://nature.com/articles/s41586-025-XXXXX |
| Citation Count | 3400 |
| Personal Rating | — |
| Related Papers | → AlphaFold 2 → RoseTTAFold |

### Row 4 — Negative Result Paper
| Field | Value |
|-------|-------|
| Paper Title | Scaling Laws for Reward Overoptimization in RLHF |
| Authors | Gao, L. et al. |
| Year | 2024 |
| Venue | Conference (ICML) |
| Publication Name | ICML 2024 |
| Status | Summarized |
| Research Area | Reinforcement Learning |
| Key Finding | Beyond a certain scale, reward model over-optimization causes policy degradation — bigger is not always better for reward models. |
| My Notes | Important negative result! This directly impacts my work on reward model design. Need to cite this. |
| Tags | Negative Result, Open Problem |
| Reading Date | 2026-04-28 |
| PDF Link | https://arxiv.org/abs/2402.xxxxx |
| Citation Count | 210 |
| Personal Rating | 4 |
| Related Papers | → InstructGPT → Constitutional AI |

### Row 5 — Systems Paper (Archived)
| Field | Value |
|-------|-------|
| Paper Title | vLLM: Easy, Fast, and Cheap LLM Serving with PagedAttention |
| Authors | Kwon, W. et al. |
| Year | 2023 |
| Venue | Conference (SOSP) |
| Publication Name | SOSP 2023 |
| Status | Archived |
| Research Area | Systems |
| Key Finding | PagedAttention manages KV cache memory like virtual memory paging, achieving near-zero waste and 2-4x throughput improvement over existing systems. |
| My Notes | Read this for the infrastructure chapter. Practical but not directly relevant to my current focus on reasoning. Good reference for serving chapters. |
| Tags | Implementation Available, Landmark |
| Reading Date | 2026-03-10 |
| PDF Link | https://arxiv.org/abs/2309.06180 |
| Citation Count | 1800+ |
| Personal Rating | 4 |
| Related Papers | → FlexGen → Orca |
