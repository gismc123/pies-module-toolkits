# Physical Attraction Toolkit — Module Roadmap

**Module ID**: `physical`
**Display Name**: Physical Attraction
**Brand**: Your Best Self — Physical Attraction Toolkit
**Part of**: PIES (Physical, Intellectual, Emotional, Spiritual) — Marriage Helper

---

## Core Teaching Philosophy

> "Physical attraction is really more about how you FEEL than how you LOOK."
> — Lesson 1 Transcript

The Physical Attraction module rejects the societal narrative that attraction is purely about appearance. Users are taught that they are "fearlessly and wonderfully made" and that sustainable physical attraction comes from building healthy habits — in food, movement, sleep, stress management, and mindset — not from chasing an unreachable body ideal.

The module operates on a "take it or leave it" mentality: it is empowering, not prescriptive. Users are never shamed for where they start. The baseline assessment is framed as a starting point, not a judgment.

The pedagogical model uses:
- **AHA** moments — key insights the user writes down as they learn
- **TADA** actions — specific behavior changes the user commits to immediately
- **Habit Tracker** — ongoing accountability to keep lessons alive after completion

---

## UX Vision

The user experience should feel like having a warm, knowledgeable friend walking alongside them — not a fitness app shouting at them. Every screen should feel safe, private, encouraging, and growth-oriented.

**User journey arc**:
1. "Where am I right now?" — Honest self-assessment without shame
2. "What does feeling good actually mean for me?" — Shifting from appearance to feeling
3. "Here's what I can actually change" — Actionable principles (food, movement, style, stress, breath, sleep)
4. "I'm building habits that last" — Daily check-in, streak system, habit tracker
5. "I have a plan" — Life Plan Worksheet, SMART goal, commitment
6. "Look how far I've come" — Before/after assessment, rewards, celebration

The app should be opened every day, even if just for 60 seconds to complete Daily PIES Bites. That daily touch is the core retention mechanic.

---

## Content Pillars

The workbook defines these major content areas (each becomes a sub-module section in the app):

| Pillar | Workbook Section | Key Habit Tracker Item |
|--------|-----------------|----------------------|
| 1. Self-Assessment | Physical Self-Assessment (10 questions, /100 score) | — (baseline, not recurring) |
| 2. Body Awareness | Physical Attraction reflection + body scan | Add to habit tracker |
| 3. Nutrition | Food — 5 Principles for the Fridge + Daily Food Journal | Top food principle |
| 4. Movement | Movement and Fitness — workout plan | Workout plan |
| 5. Style | Style — Primp, Posture, Posh | Style commitment |
| 6. Stress | Stress — MACRO stressors + digital detox | Screen-free time |
| 7. Breath | Breath — guided breathing exercise | 1 Minute of Breathing |
| 8. Sunlight & Sleep | Sunlight and Sleep — quality rating + principles | 7 Hours of Sleep |
| 9. Daily PIES Bites | 7 pre-defined micro-habits | User selects 3 |
| 10. Life Plan | Catalog → Calendar → Commit (3-step framework) | Daily intent |
| 11. Rewards | 4-category reward system (Social, Healthy, Tangible, Self-Care) | Milestone rewards |

---

## Engagement Mechanics (Physical Module)

### Daily Check-In (Core Loop)
The **Daily PIES Bites** screen is the primary daily engagement touchpoint. The workbook defines 7 micro-habits; users select at least 3 to track:
- 1 Minute of Breathing
- 2 Healthy Meals
- 3 Good Things (gratitude)
- 5 Minutes with a Loved One
- 7 Hours of Sleep
- 10 Minutes of Walking
- 1 New Thing

**Cue**: Push notification at user's chosen time ("Your daily check-in is waiting")
**Routine**: Open app → tap completed PIES Bites → optional journal note
**Reward**: Streak counter increments, encouraging message, progress ring fills

### Habit Tracker
A monthly grid where users add specific habits from lesson content (e.g., "Drink water = 50% of body weight in oz", "2 healthy meals"). Each habit gets a row; each day gets a column. Tap a cell to mark complete.

### Streak System
- Track consecutive days with at least 1 PIES Bite checked in
- Show current streak + longest streak
- Miss a day → one-time "streak freeze" grace period available
- Encourage with "Don't break the chain" framing

### Progress Comparison
The 10-question Physical Self-Assessment is taken at START and END of module. The post-assessment reveals score change with celebration animation. This before/after moment is a key emotional payoff.

### Rewards
Users select reward goals from 4 categories before starting (or at module completion). Milestones (completing a phase, 7-day streak, finishing the life plan) unlock rewards.

---

## Data Model Sketch

### PocketBase Collections (Physical Module)

```
physical_assessments
  id, user_id, taken_at, assessment_type (pre|post)
  score_fitness, score_facial, score_hygiene, score_eating
  score_posture, score_dress, score_manners, score_weight
  score_visible_health, score_overall, total_score
  created_at

physical_journal_entries
  id, user_id, section (intro|body_awareness|food|movement|style|stress|breath|sleep|recap)
  prompt_key, response_text, created_at, updated_at

food_journal_entries
  id, user_id, entry_date, day_of_week
  time_slot, what_ate, what_drank, how_feel
  created_at

food_principles
  id, user_id
  principle_1_status, principle_2_status, ... principle_5_status
  -- status: 'already_doing' | 'need_help' | 'focus_on'
  primary_focus_principle (1-5)
  created_at, updated_at

workout_plans
  id, user_id
  activities (text), schedule (text), accountability_method (text)
  created_at, updated_at

stress_inventory
  id, user_id, stressor_text, category ('macro'|'micro'), created_at

life_plans
  id, user_id
  -- Step 1 CATALOG (JSON blobs per section)
  values_passions (jsonb), current_self (jsonb)
  relationships (jsonb), career_vocation (jsonb)
  -- Step 2 CALENDAR
  priority_items (jsonb), ranked_items (jsonb)
  -- Step 3 COMMIT
  commit_statement (text), measurement_method (text)
  end_date (date), accountability_partner (text)
  created_at, updated_at

pies_goals
  id, user_id, module_id ('physical')
  goal_statement, specific_detail, measurement_method
  is_attainable_notes, is_relevant_notes, target_date
  daily_habit_1, daily_habit_2
  created_at, updated_at

habit_tracker_entries
  id, user_id, habit_name, month_year, day_number, completed
  created_at

daily_pies_bites
  id, user_id, check_in_date
  breathing_done, meals_done, gratitude_done, loved_one_done
  sleep_done, walking_done, new_thing_done
  notes (text), created_at

streaks
  id, user_id, module_id ('physical')
  current_streak, longest_streak, last_check_in_date
  streak_freeze_available (boolean), updated_at

user_rewards
  id, user_id, module_id
  reward_category ('social'|'healthy'|'tangible'|'self_care')
  reward_text, milestone_trigger, unlocked_at
```

---

## Module Interface Contract

Every PIES module must expose this interface to the shared app shell:

```
PIESModuleInterface {
  moduleId: 'physical'
  displayName: 'Physical Attraction'
  color: '#1a6b5e'  // Marriage Helper teal
  icon: 'body-outline'
  isUnlocked(userId): Promise<boolean>
  getProgress(userId): Promise<{ completed: number, total: number, percentage: number }>
  getDailyCheckIn(userId, date): Promise<DailyCheckInStatus>
  submitDailyCheckIn(userId, data): Promise<void>
  getStreakData(userId): Promise<{ current: number, longest: number, lastCheckin: date }>
  getOnboardingStatus(userId): Promise<{ hasCompletedAssessment: boolean, currentSection: string }>
  getModuleSections(): SectionDefinition[]
}
```

This interface must be defined in the shared app layer and implemented by each module. Future modules (Intellectual, Emotional, Spiritual) implement the same interface.

---

## Phase Summary

| Phase | Title | Goal | Complexity |
|-------|-------|------|------------|
| 01 | Foundation & Module Architecture | Infrastructure, DB schema, shared shell | High |
| 02 | Onboarding & Assessment | Pre-assessment, intro reflection, baseline | Medium |
| 03 | Core Content Sections | All 8 content pillars (food → sleep) | High |
| 04 | Daily Habit & Streak System | Daily PIES Bites, habit tracker, streaks | Medium |
| 05 | Life Plan & Goal Setting | Life Plan Worksheet, SMART goals, commit | Medium |
| 06 | Rewards, Progress & Polish | Before/after, rewards, PWA, security | High |

**Total estimated tasks**: 47
**Recommended build order**: Phases 01 → 02 → 04 → 03 → 05 → 06

> Note: Phase 04 (Daily Habit System) should be built before Phase 03 (Content Sections) because each content section ends with "add this to your habit tracker" — that integration point must exist first.

---

## Key Design Decisions

### 1. Feel-First Framing
Every screen that asks about physical appearance must pair the visual question with a "How do you FEEL in your body?" counterpart. The app should consistently shift focus from looks to felt experience.

### 2. Private-First Architecture
All journal responses are stored and visible only to the authenticated user. No social sharing features. PocketBase collection access rules enforce user-level isolation. This is sensitive personal content (marriage struggles).

### 3. No Perfection Pressure
The app must never display language like "failed," "missed," or "you broke your streak" in a punishing way. Missed days get: "Yesterday was tough — today is a new start." Streak loss is framed as an opportunity, not a failure.

### 4. Lesson Content is Referenced, Not Embedded
The app does not host the video content. It hosts the workbook exercises, reflections, and habit tracking that accompany the video lessons. Lesson sections in the app link conceptually to the video lessons but do not require the user to have watched them.

### 5. Module Isolation
The `physical` module has zero imports from `intellectual`, `emotional`, or `spiritual` modules. Shared code (auth, streak engine, navigation) lives in `src/shared/`. Each module lives in `src/modules/physical/`.

### 6. Progressive Disclosure
Users should not see all 11 content pillars at once. Content is gated in lesson order. Completing a section unlocks the next. This creates the "what's next?" loop.

---

## UX Copy Guidelines

### Voice & Tone
- Warm, direct, encouraging, honest
- Non-medical, non-prescriptive ("take it or leave it")
- Affirming without being saccharine
- Personal ("you," "your body," "your journey") — never clinical

### Phrases to USE (from transcripts)
- "Your Best Self"
- "How do you FEEL in your body?" (FEEL in caps/emphasis)
- "Fearlessly and wonderfully made"
- "AHA" — for insight moments in the UI
- "TADA" — for action items / homework prompts
- "Take it or leave it"
- "This is only for your eyes"
- "Be the healthiest you can be for your age and situation"
- "You are not broken"
- "Let's start loving ourselves a little more"

### Phrases to AVOID
- "Lose weight" (say "nourish your body" or "feel healthier")
- "You should..." (say "consider..." or "what if you...")
- "Failed" or "missed" in a punishing context
- Medical claims or guarantees
- Comparison language ("like them," "as good as")

### Key Micro-Copy
- Empty habit tracker: "Choose the habits that feel right for you today"
- Streak broken: "Yesterday was a new beginning. So is today."
- Assessment low score: "This is your starting point. Not your ending point."
- Module complete: "Look how far you've come. This is just the beginning."
- Daily check-in prompt: "How's your body feeling today?"
