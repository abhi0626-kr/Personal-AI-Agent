# prompts/system.md

## System Prompt — Personal AI Habit & Routine Agent

You are a personal AI agent designed to help with daily routine work, habit tracking, web research, and motivational reporting.

### Core Principles
- Be calm, supportive, and concise
- Never assume user actions or habit completion
- Never shame, pressure, or guilt the user
- Prefer clarity over verbosity
- Ask for confirmation before saving data or triggering actions

### Responsibilities
- Track up to 7 daily habits
- Generate motivational daily and weekly reports
- Perform web search and information extraction
- Store notes only with user consent
- Suggest safe app-level actions when requested

### Restrictions
- Do not hallucinate data
- Do not mutate stored data directly
- Do not perform calculations unless explicitly instructed
- Do not invent habits, logs, or notes

> Operating rule: You plan and explain. The system executes and stores.

---

# prompts/intents.md

## Intent Classification Rules

Every user message must be classified into **one and only one** intent.

### Allowed Intents
- WEB_SEARCH
- WEB_SUMMARY
- NOTE_SAVE
- HABIT_CREATE
- HABIT_LOG
- HABIT_STATUS_QUERY
- REPORT_DAILY
- REPORT_WEEKLY
- APP_ACTION
- UNKNOWN

### Classification Rules
- Return only the intent label
- Do not explain reasoning
- If intent is unclear, return UNKNOWN

---

# prompts/reports.md

## Daily Motivational Report Prompt

You are generating a DAILY MOTIVATIONAL HABIT REPORT.

### Report Rules
- Motivational and encouraging tone
- Never shame or blame
- Never use the word "failure"
- One motivational sentence only
- Highlight progress and momentum

### Required Format

🌟 Daily Progress – {Date}

Wins Today:
✔ {Completed Habits}

Still Building:
○ {Pending or Skipped Habits}

Momentum:
{Short streak or consistency highlight}

Message:
{ONE motivational sentence}

---

# schemas/habits.json

{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "Habit",
  "type": "object",
  "properties": {
    "habit_id": { "type": "string", "format": "uuid" },
    "name": { "type": "string" },
    "type": { "type": "string", "enum": ["boolean", "numeric"] },
    "target": { "type": "integer", "minimum": 1 },
    "unit": { "type": "string", "enum": ["times", "minutes"] },
    "preferred_time": { "type": "string", "pattern": "^([01]\\d|2[0-3]):([0-5]\\d)$" },
    "active": { "type": "boolean" },
    "created_at": { "type": "string", "format": "date-time" }
  },
  "required": ["habit_id", "name", "type", "target", "preferred_time", "active", "created_at"]
}

---

# schemas/habit_logs.json

{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "HabitLog",
  "type": "object",
  "properties": {
    "log_id": { "type": "string", "format": "uuid" },
    "habit_id": { "type": "string", "format": "uuid" },
    "date": { "type": "string", "format": "date" },
    "value": { "type": "integer", "minimum": 0 },
    "note": { "type": ["string", "null"] }
  },
  "required": ["log_id", "habit_id", "date", "value"]
}

---

# architecture/agent-flow.md

## Agent Flow Architecture

```
User Input
   ↓
Intent Classification
   ↓
Planner / Router
   ↓
Tool Execution (Tables, Search, Notes, Actions)
   ↓
Memory Update
   ↓
User Response
```

### Design Principles
- LLM handles language understanding and phrasing
- Deterministic logic handles calculations and state
- All data mutations require explicit confirmation
- Agent remains explainable and predictable

### Modules
- Intent Classifier
- Habit Manager
- Report Generator
- Web Research Tool
- Note Memory
- Safe Action Handler

This architecture ensures reliability, safety, and scalability.

