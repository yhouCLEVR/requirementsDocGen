# Requirements Document Generator

This project provides a 10-stage PRD generation pipeline via the `/prd` slash command.

## What this project does

`/prd <product idea>` transforms a raw product description into a complete, structured Product Requirement Document optimized for Claude to consume and implement. The pipeline runs 7 automated validation stages (Prechecks) and 4 human confirmation gates (Breaks).

## How to run

```
/prd Your product idea here
```

The pipeline will guide you through all 10 stages interactively.

## Pipeline stages

| # | Type | Name | What happens |
|---|------|------|-------------|
| 1 | Precheck | Idea Translation | Raw idea → user stories + functional/non-functional requirements |
| 2 | Precheck | Deduplication | Remove duplicates, resolve conflicts, normalize language |
| 3 | **Break** | Scope Confirmation | You confirm requirements and scope boundaries |
| 4 | Precheck | Data Modeling | Entities, attributes, relationships (Crow's Foot ER) |
| 5 | **Break** | Data Confirmation | You confirm data model |
| 6 | Precheck | UI & Page Planning | Pages, routes, design tokens, navigation |
| 7 | **Break** | Flow Validation | You confirm user flows and click paths |
| 8 | Precheck | Cross-Reference Check | Traceability matrix — every FR covered by data + UI + flow |
| 9 | Precheck | Edge Cases & Constraints | Business rules, logic invariants, error handling |
| 10 | **Break** | Final Approval | You approve → Final PRD document generated |

## Behavior rules for Claude

- Never advance past a **Break** stage without an explicit human response
- Always run the stage's **self-check** before presenting output to the user
- List any self-check failures with `⚠️` prominently — do not hide them
- Apply gap resolutions from Precheck 8 automatically when they require no judgment call
- At Break stages, ask **exactly 3 questions** — no more, no less
- The final PRD's Section 10 (Implementation Notes) is addressed directly to the implementing AI agent — write it in second person ("Before implementing, verify...")
- Default design tokens to a clean, professional palette if the user provides no visual direction — state the defaults explicitly so they can be changed at Break 7
