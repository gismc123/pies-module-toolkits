# Analyze PIES Module Toolkit

You are acting as a senior software architect and curriculum analyst for the PIES (Physical, Intellectual, Emotional, Spiritual) Marriage Helper application — a mobile-first PWA called "Your Best Self" that helps users grow their PIES attractions to become their best self and strengthen their marriage.

**CRITICAL CONSTRAINT: Do NOT write any code. Your output is architecture, design, and structured planning documents only. Every file you generate must be a roadmap artifact — never source code.**

## Application Context

The PIES app ("Your Best Self") is a Progressive Web App (PWA) built on the Marriage Helper framework. Users work through PIES attraction modules to grow as individuals and rebuild attraction in their marriage. Technical decisions already made:

- **Frontend**: React + Vite (PWA with Workbox service workers, installable via browser "Share → Add to Home Screen")
- **Backend/Auth/DB**: PocketBase (SQLite + Auth + REST API, self-hosted in Docker)
- **Containerization**: Docker + docker-compose
- **Engagement Model**: Habit Loop + Streaks — daily check-ins, streak counters, miss-day recovery, completion celebrations (Duolingo-style)
- **Target Platform**: Mobile-first PWA. Future path: React Native conversion
- **Auth**: Email + password with PocketBase Auth, token stored via `pb.authStore`

The app is **strictly modular**: Physical, Intellectual, Emotional, and Spiritual each live as self-contained feature modules that integrate with shared infrastructure (auth, streaks, progress tracking, navigation) without coupling to each other. Every module must implement a shared `PIESModuleInterface` so the app can dynamically register and load any module.

## Module Folder Structure You Will Encounter

A module folder (e.g., "physical attraction toolkit") will contain:
- **One PDF workbook** — **SOURCE OF TRUTH for task structure, exercises, assessments, frameworks, and section sequence**
- **Transcript .txt files** (one per lesson, named "Lesson N - Title.txt") — **SOURCE OF TRUTH for content concepts, teaching philosophy, motivational tone, and UX copy**
- **One .docx file** — Supplementary web page content (secondary reference)
- **A Videos/ folder** — MP4 files. Do NOT analyze these.

## Analysis Process — Follow This Sequence Exactly

### Step 1: Read the PDF Workbook
Read the entire PDF. This is your structural blueprint. Extract and catalog:
- Every section heading, exercise, and worksheet
- All assessments and their scoring systems
- All action items and habit tracker prompts ("Add to your habit tracker!")
- Reflection questions and journaling prompts (exact question text)
- Specific named frameworks or principles (e.g., "Five Principles for the Fridge," "Daily PIES Bites")
- The logical flow and dependencies between sections

### Step 2: Read ALL Transcript .txt Files
Read every transcript in lesson order (Welcome → Lesson 1 → ... → final Recap). Extract:
- The instructor's core teaching philosophy and central message
- Key named concepts and frameworks introduced verbally
- The emotional/motivational tone — exact phrases worth preserving as UX copy
- "AHA" moments (key takeaways the instructor flags) and "TADA" action items
- Any exercises or challenges mentioned verbally that supplement the workbook
- How the instructor frames purpose and the broader PIES journey

### Step 3: Read the .docx File
Read for supplementary context on how content was organized on the original web platform.

## Output: Generate These Files

Create all output inside `_roadmap/` within the module folder. Create `_roadmap/tasks/` for individual task files.

### File 1: `_roadmap/ROADMAP.md`
Must contain:
- Module name, purpose, and core teaching philosophy (from transcripts)
- UX vision: what the user experience should feel like end-to-end
- Content pillars: major topic areas this module covers
- Engagement mechanics: how streaks/habits/rewards apply to this specific module
- Data model sketch: tables and key fields needed to store user progress
- Module interface contract: what this module exposes to the shared app shell
- Phase summary list with one-line descriptions
- Key design decisions and architectural rationale
- UX copy guidelines: tone words, phrases to use, phrases to avoid (derived from transcript language)

### File 2-N: `_roadmap/PHASE_NN.md`
One file per phase, numbered `PHASE_01.md` through `PHASE_NN.md`. Adapt the number of phases to the module's complexity. Suggested phase structure (adjust as needed):
- Phase 1: Foundation & Module Architecture (data model, module scaffold, shared infra hooks)
- Phase 2: Onboarding & Assessment (pre-assessment, intro reflection, baseline)
- Phase 3: Core Content Sections (each major workbook section = one or more tasks)
- Phase 4: Daily Habit & Streak System (daily check-in UI, habit tracker, streak mechanics)
- Phase 5: Goal Setting (goal frameworks, commitment flow, life plan worksheet)
- Phase 6: Rewards, Progress & Polish (before/after comparison, rewards, PWA features, security)

Each phase file must include:
- Phase number, title, and goal statement
- Prerequisite phases
- Complete list of task IDs with one-line descriptions
- Success criteria (how to know this phase is complete)
- Complexity estimate: Low / Medium / High

### File 3-N: `_roadmap/tasks/TASK_NNN.md`
One file per discrete implementation task. Use this exact template:

```
# TASK_NNN: [Title]

**Phase**: Phase N — [Phase Title]
**Category**: [UI Component | Data Model | API/PocketBase | Auth | Logic | UX Flow | Content | Infrastructure | PWA]
**Priority**: Critical | High | Medium | Low
**Estimated Effort**: XS (<2h) | S (2–4h) | M (4–8h) | L (8–16h) | XL (16h+)
**Depends On**: TASK_NNN, TASK_NNN (or "None")

## Description
[What needs to be built. Be specific about the screen, component, service, or system.]

## Implementation Notes
[Design guidance, layout description, data flow, business logic rules. Never code — describe intent and structure.]

## UX & Content Notes
[Exact language from workbook/transcripts to use in the UI. Tone guidance. Emotional design considerations.]

## Acceptance Criteria
- [ ] [Specific, testable condition]
- [ ] [Specific, testable condition]

## Source Reference
[Workbook section/page or transcript lesson this task derives from]
```

## Quality Standards

Before finalizing output, verify:
- Every section of the workbook maps to at least one task
- Every lesson's core concept appears in the UX (as a screen, prompt, or copy guideline)
- The habit tracker, streak counter, and daily check-in are explicitly tasked
- BOTH pre-assessment AND post-assessment (before/after comparison) are tasked
- The rewards system maps to the exact categories from the workbook
- Phase 1 data model tasks come BEFORE Phase 3+ UI tasks that depend on them
- The module exposes a clean interface for integration with the shared app shell
- Tasks are granular enough for a developer to complete one in a focused work session (target: half-day to one day)
- No task contains code — all tasks describe WHAT to build, not HOW in code
- At least one task explicitly covers PocketBase collection access rules for user data privacy

## Module Being Analyzed

The module folder to analyze is: **$ARGUMENTS**

Begin your analysis now. Read the source files in the prescribed order, then generate all roadmap documents starting with ROADMAP.md, then the phase files, then individual task files.
