# ai-intern-assignment-[YourName]

**Name:** Aastha Gupta
**Email:** [aasthagupta0604@gmail.com]  
**Date of Submission:** [16 April 2026]

---

## Overview

This submission demonstrates a complete lead capture and automation pipeline using HTML/CSS/JS and N8N. It includes a frontend form, backend workflows, and a live webhook integration.

---

## Part A — Lead Capture Form (`part-a/index.html`)

A responsive student enquiry form built using pure HTML, CSS, and JavaScript.

**Features:**
- 6 required fields with validation (name, email, country, course level, university, message)
- Regex email validation and inline error messages
- Visual feedback (red/green borders)
- 300-character live counter
- Progress indicator for completed fields
- Thank-you state without page reload
- JSON payload logged to console

**Run:** Open directly in browser.

---

## Part B — N8N Workflows (`part-b/`)

### B1 — Lead Notification Workflow

**Trigger:** Webhook (POST `/student-lead`)

**Flow:**
- Webhook → Set → IF (PG/PhD vs UG)
- PG/PhD → Email notification  
- UG → Google Sheets logging  
- Respond to Webhook → returns JSON confirmation  

---

### B2 — Scheduled University Fetch

**API:** Hipolabs Universities API (free, no auth)

**Flow:**
- Cron (daily 9 AM)
- Fetch UK universities
- Code node:
  - Filter valid entries
  - Deduplicate by name
  - Limit to top 20
- Clean structured output

---

## Part C — Webhook Integration (`part-c/index.html`) ✨

Extends Part A with live N8N integration.

**Features:**
- Dynamic webhook URL input
- `fetch()` POST request with JSON payload
- Loading spinner during submission
- Displays workflow response in UI
- Error handling with retry support
- Debug panel showing request/response
- Simulated mode if no webhook is set

**Demo Steps:**
1. Activate B1 workflow in N8N  
2. Paste webhook URL in form  
3. Submit → observe response  

**Loom Demo:** [INSERT LINK]

---

## Challenges Faced

- **Webhook response clarity:** Added explicit response node for meaningful UI feedback  
- **Radio validation UX:** Custom inline error handling for better user experience  
- **API data cleaning:** Used JS logic to deduplicate and structure results  

---

## Structure

```
ai-intern-assignment/
├── part-a/
│   └── index.html
├── part-b/
│   ├── workflow-b1-lead-notification.json
│   ├── workflow-b2-scheduled-fetch.json
│   ├── screenshot-b1.png
│   └── screenshot-b2.png
├── part-c/
│   ├── index.html
│   └── loom-link.txt
└── README.md
```

---

## Commit History

This repository was built with at least one commit per part, in order:

1. `feat: Part A – lead capture form with validation and progress bar`
2. `feat: Part B – N8N workflow JSONs for B1 (lead notification) and B2 (scheduled fetch)`
3. `feat: Part C – webhook integration with loading state and response display`
4. `docs: README with full documentation and API rationale`