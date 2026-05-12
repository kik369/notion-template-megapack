# Freelancer OS — Client CRM + Project Tracker + Invoice System

## Purpose
A complete operating system for independent professionals. Manage your entire freelance workflow from a single Notion dashboard — track leads, manage active projects, log billable hours, generate invoices, and monitor income. Eliminates the need for separate CRM, project management, and accounting tools.

---

## Properties (14 total)

| # | Property Name | Type | Description |
|---|--------------|------|-------------|
| 1 | **Client Name** | Text | Full name or company name |
| 2 | **Status** | Select | Lead / Negotiating / Active / Past / Inactive |
| 3 | **Project Name** | Text | Current or most recent project title |
| 4 | **Project Status** | Select | Not Started / In Progress / Review / Complete / Cancelled |
| 5 | **Priority** | Select | Low / Medium / High / Urgent |
| 6 | **Rate (USD/hr)** | Number | Hourly billing rate |
| 7 | **Estimated Hours** | Number | Estimated total hours for current project |
| 8 | **Hours Logged** | Number | Total hours logged so far |
| 9 | **Invoice Status** | Select | Draft / Sent / Paid / Overdue / Written Off |
| 10 | **Invoice Amount (USD)** | Number | Dollar amount on latest invoice |
| 11 | **Date Invoiced** | Date | Date the invoice was sent |
| 12 | **Date Paid** | Date | Date payment was received (empty if unpaid) |
| 13 | **Contact Email** | Email | Primary contact email |
| 14 | **Tags** | Multi-Select | Design / Development / Consulting / Writing / Marketing / Retainer |

---

## Views (4)

### 1. Table View — "All Clients"
Column layout: Client Name → Status → Project Name → Project Status → Priority → Rate → Hours Logged → Invoice Status → Invoice Amount → Tags
- Sort by: Priority (descending), then Status (ascending)
- Filter: Show all (no filter)

### 2. Board View — "Pipeline by Status"
Group by: Status (column groups: Lead → Negotiating → Active → Past → Inactive)
Card preview: Client Name, Project Name, Priority, Invoice Amount
- Lane 1 (Lead): Prospects you have reached out to
- Lane 2 (Negotiating): Active conversations, proposals sent
- Lane 3 (Active): Current paying work
- Lane 4 (Past): Completed contracts, potential for re-engagement
- Lane 5 (Inactive): One-off clients, paused accounts

### 3. Calendar View — "Invoice Calendar"
Date field: Date Invoiced
Color coding: Invoice Status
- Green: Paid
- Yellow: Sent (awaiting payment)
- Red: Overdue
- Grey: Draft / Written Off

### 4. Gallery View — "Client Cards"
Card layout: Large cover image (upload a logo or brand image) → Client Name (title) → Status badge → Tags → Contact Email
- Sort by: Date Paid (most recent first)
- Filter: Status is Active OR Status is Negotiating

---

## Example Data Rows

### Row 1 — Active Design Retainer
| Field | Value |
|-------|-------|
| Client Name | Brightline Media |
| Status | Active |
| Project Name | Q2 Brand Refresh |
| Project Status | In Progress |
| Priority | High |
| Rate (USD/hr) | 120 |
| Estimated Hours | 40 |
| Hours Logged | 22 |
| Invoice Status | Sent |
| Invoice Amount (USD) | 2640 |
| Date Invoiced | 2026-04-28 |
| Date Paid | — |
| Contact Email | alice@brightlinemedia.com |
| Tags | Design, Retainer |

### Row 2 — Lead Prospect
| Field | Value |
|-------|-------|
| Client Name | NovaTech Solutions |
| Status | Lead |
| Project Name | API Documentation Overhaul |
| Project Status | Not Started |
| Priority | Medium |
| Rate (USD/hr) | 150 |
| Estimated Hours | 60 |
| Hours Logged | 0 |
| Invoice Status | Draft |
| Invoice Amount (USD) | 0 |
| Date Invoiced | — |
| Date Paid | — |
| Contact Email | hello@novatech.io |
| Tags | Development, Writing |

### Row 3 — Paid & Completed
| Field | Value |
|-------|-------|
| Client Name | Willow & Ash Studio |
| Status | Past |
| Project Name | E-Commerce Site Copy |
| Project Status | Complete |
| Priority | Urgent |
| Rate (USD/hr) | 100 |
| Estimated Hours | 25 |
| Hours Logged | 28 |
| Invoice Status | Paid |
| Invoice Amount (USD) | 2800 |
| Date Invoiced | 2026-03-15 |
| Date Paid | 2026-03-22 |
| Contact Email | orders@willowash.com |
| Tags | Writing, Consulting |

### Row 4 — Overdue Invoice
| Field | Value |
|-------|-------|
| Client Name | Zenith AI Corp |
| Status | Active |
| Project Name | Prompt Engineering Sprint |
| Project Status | Complete |
| Priority | High |
| Rate (USD/hr) | 200 |
| Estimated Hours | 15 |
| Hours Logged | 18 |
| Invoice Status | Overdue |
| Invoice Amount (USD) | 3600 |
| Date Invoiced | 2026-04-01 |
| Date Paid | — |
| Contact Email | finance@zenithai.com |
| Tags | Development, Consulting |

### Row 5 — Inactive Past Client
| Field | Value |
|-------|-------|
| Client Name | Arbor Coffee Roasters |
| Status | Inactive |
| Project Name | Brand Identity Package |
| Project Status | Complete |
| Priority | Low |
| Rate (USD/hr) | 85 |
| Estimated Hours | 20 |
| Hours Logged | 22 |
| Invoice Status | Paid |
| Invoice Amount (USD) | 1870 |
| Date Invoiced | 2026-02-10 |
| Date Paid | 2026-02-18 |
| Contact Email | hi@arborcoffee.com |
| Tags | Design |
