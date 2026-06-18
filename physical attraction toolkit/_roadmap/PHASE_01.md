# PHASE 01: Foundation & Module Architecture

**Phase Goal**: Establish the complete technical foundation — Docker environment (nginx + PocketBase), PocketBase collections, React PWA scaffold, shared app shell, module registry, and the streak engine data model — so all subsequent phases can build on a stable, tested base.

**Prerequisite Phases**: None (this is the foundation)

**Complexity**: High

---

## Tasks in This Phase

| Task ID | Title | Category | Priority |
|---------|-------|----------|----------|
| TASK_001 | Docker Compose Service Definition | Infrastructure | Critical |
| TASK_002 | PocketBase Configuration & Auth | API/Auth | Critical |
| TASK_003 | React + Vite PWA Project Scaffold | Infrastructure | Critical |
| TASK_004 | Module Registry & Routing Architecture | Logic | Critical |
| TASK_005 | Shared User Profile Schema & PocketBase Collections | Data Model | Critical |
| TASK_006 | Physical Module PocketBase Collections | Data Model | Critical |
| TASK_007 | App Navigation Shell | UI Component | High |
| TASK_008 | Design System & Brand Theme | UI Component | High |
| TASK_009 | Streak Engine Data Model & Service Definition | Data Model | High |

---

## Task Descriptions

### TASK_001 — Docker Compose Service Definition
Define the full `docker-compose.yml` with services: `frontend` (React/Vite via nginx) and `pocketbase` (auth + SQLite database). nginx proxies `/api/` and `/_/` to PocketBase so everything runs through a single port (903). Include dev and production compose variants. Define `.env.example` with all required environment variables.

### TASK_002 — PocketBase Configuration & Auth
Configure PocketBase: create admin account, enable email+password auth with email verification, set up PocketBase client connection (`pocketbase` npm package). Define the auth flow: sign up → email verify → sign in → session management via `pb.authStore`. Document access rules strategy (all collections protected by default, user can only access their own rows).

### TASK_003 — React + Vite PWA Project Scaffold
Scaffold the React + Vite project with: TypeScript, Vite PWA plugin (Workbox), React Router v6, folder structure (`src/shared/`, `src/modules/physical/`, `src/modules/_registry/`), ESLint/Prettier config, and path aliases. Define the `PIESModuleInterface` TypeScript interface that all modules must implement.

### TASK_004 — Module Registry & Routing Architecture
Design the module registry system: a central registry where each PIES module registers itself. Routes are generated dynamically from registered modules. Define how the Physical module registers its routes, components, and `PIESModuleInterface` implementation. This architecture must support adding I, E, S modules in the future with zero changes to shared code.

### TASK_005 — Shared User Profile Schema & PocketBase Collections
Define shared PocketBase collections: extend the built-in `users` collection with custom fields (onboarding_complete, preferred_check_in_time, notifications_enabled, push_subscription). Create `streaks` and `user_module_progress` collections. Apply access rules: users can only read/write their own rows.

### TASK_006 — Physical Module PocketBase Collections
Create all Physical module-specific PocketBase collections as defined in ROADMAP.md: `physical_assessments`, `physical_journal_entries`, `food_journal_entries`, `food_principles`, `workout_plans`, `stress_inventory`, `life_plans`, `pies_goals`, `habit_tracker_entries`, `daily_pies_bites`, `user_rewards`. Apply user-isolation access rules to all collections. Create necessary unique indexes.

### TASK_007 — App Navigation Shell
Design the persistent app shell: bottom navigation bar (4 tabs: Physical, Intellectual, Emotional, Spiritual — with locked state for unavailable modules), top header (app name "Your Best Self," streak badge, profile avatar), and a module home page layout component. The shell must work on mobile (375px+) and feel native. Locked module tabs show a lock icon and "Coming Soon" on tap.

### TASK_008 — Design System & Brand Theme
Define the complete design system: color palette (Marriage Helper teal #1a6b5e, cream/off-white #f5f0eb, warm gray, accent colors per module), typography scale (system font stack, size/weight tokens), spacing system (4px base grid), component primitives (Button, Card, Input, Slider, ProgressBar, Badge, Modal), dark mode support via CSS custom properties. All components must be mobile-first with 44px minimum touch targets.

### TASK_009 — Streak Engine Data Model & Service Definition
Define the streak calculation logic as a documented service spec: how check-ins are recorded, how streaks are counted, what counts as a "break," how the streak freeze works (user gets 1 freeze per 30 days, auto-consumed on first missed day), longest streak tracking. This is a service spec/data flow document, not code. Define the client-side service that will implement it (streak logic runs client-side; PocketBase hook can be used for server-side validation if needed).

---

## Success Criteria

- [ ] `docker-compose up` starts the application (frontend + PocketBase running together)
- [ ] A user can register, confirm email, and sign in
- [ ] The Physical module is registered and its routes resolve
- [ ] All PocketBase collections are created with correct schemas and access rules
- [ ] The design system is documented and primitive components are specified
- [ ] The `PIESModuleInterface` is defined and documented
- [ ] Navigation shell renders on mobile with Physical tab active, others locked
- [ ] Streak engine data model is fully specified with all edge cases documented
