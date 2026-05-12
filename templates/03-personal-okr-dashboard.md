# Personal OKR Dashboard — Goals, Key Results, Habits, Weekly Reviews

## Purpose
A personal outcomes-management system inspired by the OKR (Objectives & Key Results) framework adapted for individual use. Set quarterly objectives, track measurable key results, build supporting habits, and conduct structured weekly reviews. Bridges the gap between strategic goals and daily execution without the overhead of enterprise OKR tools.

---

## Properties (13 total)

| # | Property Name | Type | Description |
|---|--------------|------|-------------|
| 1 | **Objective** | Text | The inspirational goal you want to achieve |
| 2 | **Quarter** | Select | Q1 2026 / Q2 2026 / Q3 2026 / Q4 2026 / Annual |
| 3 | **Category** | Select | Career / Health & Fitness / Financial / Learning & Skills / Relationships / Creative / Personal Growth |
| 4 | **Key Result** | Text | Measurable outcome that defines success for the objective |
| 5 | **KR Target** | Number | Target value for the key result |
| 6 | **KR Current** | Number | Current progress toward the target |
| 7 | **KR Unit** | Text | Unit of measurement (e.g., "kg", "articles", "revenue $", "days") |
| 8 | **Confidence Score** | Select | 1 (Stuck) / 2 (Uncertain) / 3 (On Track) / 4 (Confident) / 5 (Crushing It) |
| 9 | **Habit Name** | Text | Supporting daily or weekly habit linked to this OKR |
| 10 | **Habit Frequency** | Select | Daily / 3x Week / Weekly / Weekend Only |
| 11 | **Habit Streak** | Number | Consecutive days/weeks completed |
| 12 | **Weekly Review Date** | Date | Date of the most recent weekly review entry |
| 13 | **Review Notes** | Text (Long) | Reflections, blockers, wins from weekly review |

---

## Views (4)

### 1. Table View — "OKR Tracker"
Columns: Objective → Quarter → Category → Key Result → KR Current → KR Target → Progress (formula: KR Current / KR Target) → Confidence Score
- Sort by: Confidence Score (ascending, so stuck items rise to top)
- Filter: Quarter is Current Quarter

### 2. Board View — "Confidence Board"
Group by: Confidence Score (5 columns)
- **1 (Stuck)** — Needs immediate attention or pivot
- **2 (Uncertain)** — At risk, requires more effort
- **3 (On Track)** — Steady progress, maintain momentum
- **4 (Confident)** — Ahead of schedule
- **5 (Crushing It)** — Exceeding expectations

### 3. Calendar View — "Habit & Review Calendar"
Date field: Weekly Review Date
- Each review date shows the habit streak and notes snippet
- Color by Category: Career → Blue, Health → Green, Financial → Yellow, Learning → Purple

### 4. Gallery View — "Objective Cards"
Card layout: Objective (title) → Category badge → Quarter → Confidence Score (emoji) → Progress bar (formula) → KR summary line
- Sort: Category (alphabetical)
- Filter: Quarter is Current Quarter

---

## Rollup / Formula Fields

**Progress %** — Formula: `round(KR Current / KR Target * 100)` → displayed as a percentage bar

**Days Remaining in Quarter** — Formula using `now()` and quarter end date from a companion date table

**Overall OKR Score** — Rollup: Average of all KR Progress % values grouped by Objective

---

## Example Data Rows

### Row 1 — Career Objective
| Field | Value |
|-------|-------|
| Objective | Land a Senior Staff Engineering Role |
| Quarter | Q2 2026 |
| Category | Career |
| Key Result | Complete 3 system design deep-dives published on blog |
| KR Target | 3 |
| KR Current | 1 |
| KR Unit | articles |
| Confidence Score | 3 (On Track) |
| Habit Name | Study system design 45 min daily |
| Habit Frequency | Daily |
| Habit Streak | 12 |
| Weekly Review Date | 2026-05-11 |
| Review Notes | First article published and got 2k reads. Need to speed up on second — scope creep is real. |

### Row 2 — Health Objective
| Field | Value |
|-------|-------|
| Objective | Run a Sub-45 Min 10K |
| Quarter | Q2 2026 |
| Category | Health & Fitness |
| Key Result | Run 4x per week consistently |
| KR Target | 60 |
| KR Current | 42 |
| KR Unit | runs (count) |
| Confidence Score | 4 (Confident) |
| Habit Name | Evening stretch & foam roll |
| Habit Frequency | Daily |
| Habit Streak | 8 |
| Weekly Review Date | 2026-05-11 |
| Review Notes | Hit 42 runs — 70% of target. Pace improving. Need to add speed work. |

### Row 3 — Financial Objective (At Risk)
| Field | Value |
|-------|-------|
| Objective | Build a 6-Month Emergency Fund |
| Quarter | Q2 2026 |
| Category | Financial |
| Key Result | Save $15,000 by end of quarter |
| KR Target | 15000 |
| KR Current | 6200 |
| KR Unit | $ saved |
| Confidence Score | 2 (Uncertain) |
| Habit Name | Track daily expenses in spreadsheet |
| Habit Frequency | Daily |
| Habit Streak | 5 |
| Weekly Review Date | 2026-05-11 |
| Review Notes | Car repair ate into savings. Need to cut dining out budget to get back on track. |

### Row 4 — Learning Objective
| Field | Value |
|-------|-------|
| Objective | Become Fluent in Spanish (Conversational) |
| Quarter | Q2 2026 |
| Category | Learning & Skills |
| Key Result | Complete 50 Duolingo lessons + 10 Italki sessions |
| KR Target | 50 |
| KR Current | 32 |
| KR Unit | lessons |
| Confidence Score | 3 (On Track) |
| Habit Name | 15 min Duolingo + 1 Italki session/week |
| Habit Frequency | Daily |
| Habit Streak | 6 |
| Weekly Review Date | 2026-05-10 |
| Review Notes | Duolingo streak steady. Italki coach said my pronunciation is improving noticeably. |

### Row 5 — Crushing It (Creative)
| Field | Value |
|-------|-------|
| Objective | Launch a Side-Project SaaS to $100 MRR |
| Quarter | Q2 2026 |
| Category | Creative |
| Key Result | Ship MVP and acquire 10 paying users |
| KR Target | 10 |
| KR Current | 14 |
| KR Unit | paying users |
| Confidence Score | 5 (Crushing It) |
| Habit Name | Ship one feature or fix per weekend |
| Habit Frequency | Weekly |
| Habit Streak | 8 |
| Weekly Review Date | 2026-05-11 |
| Review Notes | Hit 14 users. Unbelievable. Raised MRR to $140. Planning a small price increase for next cohort. |
