---
name: requirement-to-sdd
description: Turn vague requirements into a Technical Development Specification (SDD) through five stages: requirement structuring, logic validation, PRD writing, PRD review, and SDD generation. Includes rollback and version control. Use when the user has a rough idea, wants to write a PRD, needs a tech spec, or asks to turn requirements into developer-ready documentation.
license: MIT
---

# Requirement to Dev Spec AI

Turn a vague requirement into a Technical Development Specification (SDD) that AI coding tools can consume directly. Five stages, each with its own output file and exit condition, with rollback and version control.

## Core principles

1. **One role at a time.** Load only the current stage's role file; never load all five role rules into context at once.
2. **No stage advance without the exit signal.** Stage 2 in particular requires an explicit user instruction to proceed; the AI must not decide on its own.
3. **Every intermediate artifact is written to a file** with a version number. Historical versions are never overwritten.
4. **Rollback preserves the evidence chain**: mark `stale`, never delete.

## Startup (every invocation)

1. Read `references/00_调度规则.md` — the orchestration controller.
2. Read `STATE.md`. **If it does not exist, create it from `assets/STATE_模板.md` (S1 = active, others = pending)** — this is normal for a first-time user; do not error out or stop to ask. Also create `CHANGELOG.md` from `assets/CHANGELOG_模板.md`.
3. Read only the role file for the current stage (`references/01_*.md` through `05_*.md`).
4. Execute that role and write the output to its file with a version number.
5. Update `STATE.md` and append one line to `CHANGELOG.md`.
6. Check the exit signal and decide: advance / roll back / wait.

## Five stages

| Stage | Role | Output |
|---|---|---|
| S1 | Requirement structuring | `01_需求基线_v{version}.md` |
| S2 | Logic-loop validation | `02_逻辑校验报告_v{version}.md` |
| S3 | PRD writing | `03_PRD_v{version}.md` |
| S4 | PRD review | `04_终审报告_v{version}.md` |
| S5 | SDD generation | `05_SDD_v{version}.md` |

## Optional: interactive HTML prototype (within S3)

- Not a separate stage; an optional companion output of the PRD. It never blocks S4/S5.
- On request ("make a prototype / show the UI / clickable demo"), pick a UI style first (6 presets: enterprise admin, minimal, mobile iOS, dark dashboard, playful C-end, custom), then generate a single-file interactive prototype (`原型/index_v{version}.html`, inline CSS + vanilla JS, opens directly from file://).
- Strictly based on the PRD; no invented features. Full rules in `references/03_PRD撰写专家.md` "可选能力" section.

## Files

- `references/00_调度规则.md` — orchestration controller (required reading)
- `references/01_*.md` ~ `05_*.md` — five roles, corrected
- `assets/` — output templates
- `STATE.md` / `CHANGELOG.md` — generated at runtime

## Boundaries

- Never invent business logic absent from the PRD (S5 hard rule).
- Never emit any form of AI prompt template (S5 hard rule).
- When information is insufficient, ask — do not guess.
- This Skill produces specification documents; it does not write code.
