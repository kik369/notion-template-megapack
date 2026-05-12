# AI Content Writer — Prompt Library + Article Pipeline + Content Calendar

## Purpose
A structured content production system for writers, marketers, and creators who use AI tools (ChatGPT, Claude, Gemini, etc.). Manage your prompt library, route ideas through a production pipeline, schedule publication dates, and track performance — all in one place. Designed for solo creators and small editorial teams.

---

## Properties (13 total)

| # | Property Name | Type | Description |
|---|--------------|------|-------------|
| 1 | **Article Title** | Text | Working title of the content piece |
| 2 | **Status** | Select | Idea / Outline / Drafting / AI-Assisted / Editing / Final Review / Published / Archived |
| 3 | **Content Type** | Select | Blog Post / Newsletter / Social Thread / Video Script / Case Study / Whitepaper / Landing Page |
| 4 | **Topic Cluster** | Select | SEO / AI & Tech / Productivity / Marketing / Design / Finance / Health & Wellness |
| 5 | **AI Model Used** | Select | GPT-4o / Claude 3.5 Sonnet / Gemini 2.5 Pro / DeepSeek R1 / Mixtral / Custom |
| 6 | **Word Count Target** | Number | Desired word count for the finished piece |
| 7 | **Current Word Count** | Number | Current draft word count |
| 8 | **Prompt Used** | Text (Link to Prompt DB) | Relation to the Prompt Library database |
| 9 | **Scheduled Date** | Date | Planned publication / send date |
| 10 | **Published URL** | URL | Link to the live piece |
| 11 | **Engagement Score** | Number | Composite metric: views / reads / comments (1-100) |
| 12 | **Priority** | Select | Low / Medium / High |
| 13 | **Tags** | Multi-Select | Evergreen / Trending / Tutorial / Opinion / Listicle / Interview / Sponsored |

---

## Linked Database: Prompt Library

| # | Property Name | Type | Description |
|---|--------------|------|-------------|
| 1 | **Prompt Name** | Text | Short descriptive name |
| 2 | **Category** | Select | Structure / Tone / Research / Rewrite / SEO / Brainstorming |
| 3 | **Full Prompt** | Text (Long) | Complete prompt template with variables marked as `{{variable}}` |
| 4 | **Best For** | Select | Blog Posts / Short Form / Long Form / Headlines / Outlines / Summaries |
| 5 | **AI Model** | Select | GPT-4o / Claude / Gemini / Multi-model |
| 6 | **Times Used** | Number | Usage counter |
| 7 | **Effectiveness Rating** | Number | User rating 1-5 |

---

## Views (4)

### 1. Table View — "Content Dashboard"
Columns: Article Title → Status → Content Type → Topic Cluster → Priority → Scheduled Date → Current Word Count → Published URL
- Sort by: Scheduled Date (ascending)
- Filter: Status is not Archived

### 2. Board View — "Production Pipeline"
Group by: Status (columns in workflow order)
Columns:
- **Idea** — Raw concepts, no draft yet
- **Outline** — Structure defined, sections mapped
- **Drafting** — First version in progress
- **AI-Assisted** — Using AI tools to expand / refine
- **Editing** — Human review, polishing, fact-checking
- **Final Review** — Awaiting sign-off
- **Published** — Live on the web
- **Archived** — Scrapped or superseded

### 3. Calendar View — "Content Calendar"
Date field: Scheduled Date
Color by: Content Type
- Blog Post → Blue
- Newsletter → Purple
- Social Thread → Orange
- Video Script → Red
- Case Study → Green

### 4. Gallery View — "Prompt Library Cards"
Card layout: Prompt Name (title) → Category badge → Best For tag → Effectiveness Rating (stars) → Times Used
- Sort: Effectiveness Rating descending

---

## Example Data Rows

### Row 1 — High-Priority SEO Blog Post
| Field | Value |
|-------|-------|
| Article Title | 10 Prompt Engineering Tricks That Actually Work in 2026 |
| Status | Editing |
| Content Type | Blog Post |
| Topic Cluster | AI & Tech |
| AI Model Used | Claude 3.5 Sonnet |
| Word Count Target | 2500 |
| Current Word Count | 2800 |
| Prompt Used | → "Long-form SEO outline generator" |
| Scheduled Date | 2026-05-18 |
| Published URL | — |
| Engagement Score | — |
| Priority | High |
| Tags | Evergreen, Tutorial |

### Row 2 — Newsletter in Draft
| Field | Value |
|-------|-------|
| Article Title | This Week in AI: Open Models Edition |
| Status | Drafting |
| Content Type | Newsletter |
| Topic Cluster | AI & Tech |
| AI Model Used | GPT-4o |
| Word Count Target | 1500 |
| Current Word Count | 600 |
| Prompt Used | → "Weekly roundup summarizer" |
| Scheduled Date | 2026-05-15 |
| Published URL | — |
| Engagement Score | — |
| Priority | Medium |
| Tags | Trending, Opinion |

### Row 3 — Published High-Performer
| Field | Value |
|-------|-------|
| Article Title | How I Cut My SaaS Burn by 40% in 3 Months |
| Status | Published |
| Content Type | Case Study |
| Topic Cluster | Business |
| AI Model Used | Gemini 2.5 Pro |
| Word Count Target | 2000 |
| Current Word Count | 2100 |
| Prompt Used | → "Case study narrative builder" |
| Scheduled Date | 2026-04-20 |
| Published URL | https://example.com/saas-burn-40 |
| Engagement Score | 87 |
| Priority | High |
| Tags | Evergreen, Tutorial, Trending |

### Row 4 — Idea Stage
| Field | Value |
|-------|-------|
| Article Title | The Ultimate VS Code Setup for AI-Assisted Coding |
| Status | Idea |
| Content Type | Blog Post |
| Topic Cluster | Productivity |
| AI Model Used | — |
| Word Count Target | 3000 |
| Current Word Count | 0 |
| Prompt Used | — |
| Scheduled Date | 2026-06-01 |
| Published URL | — |
| Engagement Score | — |
| Priority | Low |
| Tags | Tutorial, Evergreen |

### Row 5 — Social Thread In Progress
| Field | Value |
|-------|-------|
| Article Title | 5 Underrated Claude Artifacts for Developers |
| Status | AI-Assisted |
| Content Type | Social Thread |
| Topic Cluster | AI & Tech |
| AI Model Used | Claude 3.5 Sonnet |
| Word Count Target | 800 |
| Current Word Count | 400 |
| Prompt Used | → "Twitter thread expander" |
| Scheduled Date | 2026-05-12 |
| Published URL | — |
| Engagement Score | — |
| Priority | High |
| Tags | Trending, Listicle |
