# SaaS Launch Tracker — Pre-Launch Checklist + Launch Day + Post-Launch Metrics

## Purpose
A comprehensive launch operations center for SaaS founders and indie hackers. Covers the entire launch lifecycle: pre-launch prep (waitlist, landing page, pricing, legal), launch day execution (announcements, monitoring, comms), and post-launch analytics (signups, retention, revenue, NPS). Modeled after real strategies from Product Hunt, Hacker News, and email launch playbooks.

---

## Properties (15 total)

| # | Property Name | Type | Description |
|---|--------------|------|-------------|
| 1 | **Task Name** | Text | Action item description |
| 2 | **Launch Phase** | Select | Pre-Launch / Launch Day / Post-Launch (Week 1) / Post-Launch (Month 1) / Post-Launch (Month 3) |
| 3 | **Category** | Select | Product / Marketing / Legal & Finance / Infrastructure / Community / Analytics |
| 4 | **Status** | Select | Not Started / In Progress / Complete / Blocked / Skipped |
| 5 | **Priority** | Select | 🔴 Critical / 🟡 Important / 🟢 Nice-to-Have |
| 6 | **Assignee** | Text | Person responsible (or "Solo" for indie devs) |
| 7 | **Due Date** | Date | Deadline for this task |
| 8 | **Actual Completion Date** | Date | When it was actually finished |
| 9 | **Dependencies** | Text (Relation) | Links to upstream tasks that must be done first |
| 10 | **Notes / Resources** | Text (Long) | Links, instructions, templates, or references |
| 11 | **Metric Name** | Text | Key metric to track (post-launch only) |
| 12 | **Metric Target** | Number | Goal value for the metric |
| 13 | **Metric Current** | Number | Current value of the metric |
| 14 | **Metric Date** | Date | Date the metric was recorded |
| 15 | **Launch Channel** | Multi-Select | Product Hunt / Hacker News / Twitter/X / LinkedIn / Email List / Reddit / Indie Hackers |

---

## Views (5)

### 1. Table View — "Master Launch Checklist"
Columns: Task Name → Launch Phase → Category → Status → Priority → Due Date → Assignee → Dependencies
- Sort by: Due Date (ascending)
- Filter: Status is not Complete (shows pending items)

### 2. Board View — "Phase Board"
Group by: Launch Phase (5 column groups)
- **Pre-Launch** — Everything that must happen before D-Day
- **Launch Day** — Hour-by-hour execution tasks
- **Post-Launch (Week 1)** — Immediate follow-up, bug fixes, outreach
- **Post-Launch (Month 1)** — Growth pushes, onboarding improvements
- **Post-Launch (Month 3)** — Sustainability, retention, roadmap

### 3. Calendar View — "Deadline Calendar"
Date field: Due Date
Color by: Priority
- 🔴 Critical → Red
- 🟡 Important → Yellow
- 🟢 Nice-to-Have → Green

### 4. Gallery View — "Metric Dashboard"
Card layout: Metric Name (title) → Metric Current → Metric Target → Progress bar → Metric Date → Launch Phase
- Filter: Launch Phase contains "Post-Launch"
- Sort by: Metric Date (descending)

### 5. Timeline View — "Launch Gantt"
Group by: Launch Phase
Date range: Due Date → Actual Completion Date
- Shows task duration and phase overlaps at a glance

---

## Example Data Rows

### Row 1 — Pre-launch: Landing Page
| Field | Value |
|-------|-------|
| Task Name | Build and deploy landing page with email capture |
| Launch Phase | Pre-Launch |
| Category | Marketing |
| Status | Complete |
| Priority | 🔴 Critical |
| Assignee | Solo |
| Due Date | 2026-05-01 |
| Actual Completion Date | 2026-04-28 |
| Dependencies | — |
| Notes / Resources | Used Framer template → deployed to .dev domain. Waitlist form via ConvertKit. |
| Metric Name | — |
| Metric Target | — |
| Metric Current | — |
| Metric Date | — |
| Launch Channel | — |

### Row 2 — Pre-launch: Pricing & Stripe
| Field | Value |
|-------|-------|
| Task Name | Set up Stripe billing (3 pricing tiers + free trial) |
| Launch Phase | Pre-Launch |
| Category | Product |
| Status | In Progress |
| Priority | 🔴 Critical |
| Assignee | Solo |
| Due Date | 2026-05-10 |
| Actual Completion Date | — |
| Dependencies | → Stripe account verification |
| Notes / Resources | Using Stripe Checkout + webhook for provisioning. Test mode working. |
| Metric Name | — |
| Metric Target | — |
| Metric Current | — |
| Metric Date | — |
| Launch Channel | — |

### Row 3 — Launch Day: Product Hunt
| Field | Value |
|-------|-------|
| Task Name | Submit to Product Hunt + schedule launch post |
| Launch Phase | Launch Day |
| Category | Marketing |
| Status | Not Started |
| Priority | 🔴 Critical |
| Assignee | Solo |
| Due Date | 2026-05-20 |
| Actual Completion Date | — |
| Dependencies | → Landing page live → Pricing finalized → Social proof assets ready |
| Notes / Resources | PH hunter confirmed. First comment draft ready. GIF demo file attached. |
| Metric Name | — |
| Metric Target | — |
| Metric Current | — |
| Metric Date | — |
| Launch Channel | Product Hunt, Twitter/X |

### Row 4 — Post-Launch (Week 1): Signup Metric
| Field | Value |
|-------|-------|
| Task Name | — |
| Launch Phase | Post-Launch (Week 1) |
| Category | Analytics |
| Status | Complete |
| Priority | 🟡 Important |
| Assignee | Solo |
| Due Date | 2026-05-27 |
| Actual Completion Date | 2026-05-27 |
| Dependencies | — |
| Notes / Resources | Spike from PH: 340 signups in first 48h. |
| Metric Name | Total Free Trial Signups |
| Metric Target | 500 |
| Metric Current | 340 |
| Metric Date | 2026-05-27 |
| Launch Channel | Product Hunt |

### Row 5 — Post-Launch (Month 1): Conversion
| Field | Value |
|-------|-------|
| Task Name | — |
| Launch Phase | Post-Launch (Month 1) |
| Category | Analytics |
| Status | In Progress |
| Priority | 🔴 Critical |
| Assignee | Solo |
| Due Date | 2026-06-20 |
| Actual Completion Date | — |
| Dependencies | — |
| Notes / Resources | Free trial → paid conversion rate running at 12%. Target is 18%. Need to improve onboarding email sequence. |
| Metric Name | Free-to-Paid Conversion Rate |
| Metric Target | 18 |
| Metric Current | 12 |
| Metric Date | 2026-06-15 |
| Launch Channel | Email List, Twitter/X |
