---
name: module-doc
description: Use when writing comprehensive Chinese technical documentation for a software module — covering design principles, API reference, configuration, and usage. Triggers on requests like "write a user guide", "document this module", "write API docs for this feature".
---

# Module Documentation

## Overview

A technique for writing self-contained, module-level technical documentation in Chinese. The core principle: **readers understand "why" before "how"** — every design decision is explained with its motivation before showing usage.

## When to Use

- User asks to document a module, feature, or subsystem
- Need to produce a standalone guide covering design + API + usage
- Target audience is developers or technical operators
- Documentation language is Chinese

**Not for:** inline code comments, README files, changelog entries, or API-only reference (use OpenAPI/Swagger instead).

## The Three Phases

```
Research (read code) → Structure (pick chapters) → Write (apply conventions)
```

### Phase 1: Research

Before writing a single line, gather all facts:

1. **Entry points** — routers, CLI commands, WebSocket handlers
2. **Core engine** — state machines, schedulers, main business logic
3. **Data models** — DB schemas, Pydantic models, TypeScript interfaces
4. **Configuration** — env vars, settings endpoints, defaults
5. **External integrations** — webhooks, third-party APIs, message formats
6. **Frontend surfaces** — pages, components, user-facing controls
7. **Tests** — unit tests reveal edge cases and design intent

Read every relevant file. Do not guess — every number, default value, and field name must come from source code.

### Phase 2: Structure

Select chapters from this menu based on what the module actually has. Skip chapters that don't apply.

| Chapter | Include when... | Purpose |
|---------|----------------|---------|
| **Concept intro** | Always | One paragraph: what is this, in plain language |
| **Design principles** | Module has non-obvious design decisions | Why it works this way (the most valuable chapter) |
| **Quick start** | Always | Minimal steps to get running (< 5 steps) |
| **Frontend guide** | Module has UI | Page layout (ASCII art), controls table, status badges |
| **API reference** | Module has HTTP/WS endpoints | Every endpoint with full request/response JSON |
| **Data schema** | Module has DB tables | Table structure, column types, indexes |
| **Configuration** | Module has env vars or settings | All config items with defaults and valid ranges |
| **Message/payload formats** | Module sends external messages | Per-platform payload examples |
| **FAQ** | Always | Target design decisions, not basic usage |

**Chapter order matters**: Concept → Design → Quick Start → UI → API → DB → Config → Formats → FAQ. Readers flow from "what/why" to "how" to "reference".

### Phase 3: Write

Apply these conventions consistently:

#### Tables over paragraphs

When comparing items, listing fields, or showing configurations — always use tables.

```markdown
<!-- BAD: wall of text -->
The NORMAL state uses a 10-minute interval with 120s timeout.
The VERIFYING state uses 30s interval with 60s timeout...

<!-- GOOD: scannable table -->
| State | Interval | Timeout | Purpose |
|-------|----------|---------|---------|
| NORMAL | 10 min | 120s | Routine check |
| VERIFYING | 30s | 60s | Fast retry to confirm |
| ALERTING | 2 min | 60s | Monitor for recovery |
```

#### Real JSON, not schemas

API docs must show complete, realistic response examples with actual values — not abstract schemas.

```markdown
<!-- BAD -->
{ "status": "<string>", "count": "<number>" }

<!-- GOOD -->
{
  "status": "ALERTING",
  "consecutive_fails": 5,
  "last_alert_at": 1773391017.42
}
```

Follow each JSON example with a field description table:

```markdown
| Field | Type | Description |
|-------|------|-------------|
| `status` | string | Current state: NORMAL / VERIFYING / ALERTING |
| `consecutive_fails` | number | Current consecutive failure count |
```

#### ASCII art for layouts and flows

Use ASCII diagrams for state machines, page layouts, and data flows. They survive copy-paste and render in any environment.

```
         success              success (send recovery)
     ┌───────────┐       ┌──────────────────┐
     ↓           │       ↓                  │
 ┌───────┐   ┌──┴───────┐   ┌──────────┐
 │NORMAL │──→│VERIFYING │──→│ALERTING  │
 └───────┘   └──────────┘   └──────────┘
   first fail    N consecutive fails
```

#### Why before How

Every design section must answer "why this approach?" before explaining the mechanism. Use this pattern:

1. State the problem (what goes wrong without this design)
2. Show the solution (how the design solves it)
3. Detail the mechanism (how it actually works)

```markdown
<!-- Pattern: problem table → solution summary → mechanism detail -->

| Problem | How this design solves it |
|---------|--------------------------|
| Single-point fluke triggers false alarm | 3-strike confirmation before alerting |
| Repeated alerts flood the channel | Send once, retry only on delivery failure |
```

#### FAQ targets design decisions

FAQ should answer "why does it work this way?" not "how do I click the button?"

```markdown
<!-- BAD FAQ -->
Q: How do I start the monitor?
A: Click the Start button.

<!-- GOOD FAQ -->
Q: Why doesn't manual testing trigger alerts?
A: Manual tests are diagnostic tools. If they drove the state machine,
   a developer debugging could accidentally trigger alerts to the team channel.
```

## Document Template

```markdown
# <Module Name> — User Guide

> **Version**: v1.0 | **Updated**: <date>
> **Project**: <project name>

---

## Table of Contents
[numbered, linked to headings]

---

## 1. What is <Module>
[One paragraph in plain language. No jargon. End with 3 bullet points
 summarizing what it does for the user.]

---

## 2. Design Principles

### 2.1 Why <Module> is needed
[Problem table: issue → how this module solves it]

### 2.N <Each key design decision>
[Why → What → How pattern for each]

---

## 3. Quick Start
### Minimal config (N steps)
### Full config (N steps)

---

## 4. Frontend Guide (if applicable)
### 4.1 <Page Name>
[ASCII layout → controls table → status badge table]

---

## 5. API Reference
[Per endpoint: method + path → response JSON → field table]

---

## 6. Database Schema (if applicable)
[Table name → column table with types and notes]

---

## 7. Configuration Reference
[All env vars / settings: name, default, range, description]

---

## 8. Message Formats (if applicable)
[Per platform: complete payload example]

---

## 9. FAQ
[Design-decision questions, not basic usage]
```

## Quality Checklist

Before delivering the document:

- [ ] Every number and default value verified against source code
- [ ] Every API endpoint tested or traced through router → handler
- [ ] JSON examples use realistic values from actual system responses
- [ ] ASCII diagrams render correctly in monospace font
- [ ] No English-only jargon without Chinese explanation on first use
- [ ] Table of contents matches actual headings
- [ ] FAQ answers "why" questions, not "how to click" questions
- [ ] Quick Start section has 5 or fewer steps per path

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Documenting from memory instead of code | Read every file first. Verify every value. |
| Putting API schema instead of real JSON | Copy an actual response, anonymize if needed |
| Explaining "how" without "why" | Add a problem statement before every mechanism |
| FAQ repeats the user guide | FAQ should cover decisions not explained in main text |
| Mixing Chinese and English inconsistently | First mention: English term + Chinese explanation. After: use either consistently |
| Skipping Frontend guide for UI modules | If users interact via browser, document the page layout |
