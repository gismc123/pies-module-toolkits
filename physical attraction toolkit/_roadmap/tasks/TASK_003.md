# TASK_003: React + Vite PWA Project Scaffold

**Phase**: PHASE_01 — Foundation & Module Architecture
**Category**: Infrastructure
**Priority**: Critical
**Estimated Effort**: 3–4 hours
**Depends On**: TASK_001 (Docker), TASK_002 (PocketBase client)

---

## Description

Scaffold the complete React + Vite PWA project with TypeScript, folder structure, PWA plugin, routing, linting, and the `PIESModuleInterface` TypeScript interface contract.

## Implementation Notes

**Vite + React Setup**:
- `npm create vite@latest frontend -- --template react-ts`
- Install: `@vitejs/plugin-react`, `vite-plugin-pwa`, `react-router-dom`, `pocketbase`
- Install dev: `typescript`, `eslint`, `prettier`, `@typescript-eslint/parser`

**Vite Config** (`vite.config.ts`):
```typescript
plugins: [
  react(),
  VitePWA({
    registerType: 'autoUpdate',
    workbox: { globPatterns: ['**/*.{js,css,html,ico,png,svg}'] },
    manifest: { /* see TASK_046 */ }
  })
]
```

**Folder Structure**:
```
frontend/src/
  shared/
    pocketbase/        # client.ts
    auth/              # useAuth.ts, AuthGuard.tsx, LoginPage.tsx
    components/        # Button, Card, Input, Slider, etc.
    hooks/             # useStreak.ts, useProgress.ts
    types/             # PIESModuleInterface.ts, global types
  modules/
    physical/          # entire physical module
      index.ts         # module registration export
      routes.tsx       # physical module routes
      pages/
      components/
      hooks/
    _registry/
      moduleRegistry.ts
      registeredModules.ts
  App.tsx
  main.tsx
  router.tsx
```

**`PIESModuleInterface`** (`src/shared/types/PIESModuleInterface.ts`):
```typescript
export interface PIESModuleInterface {
  id: string                    // 'physical' | 'intellectual' | etc.
  displayName: string           // 'Physical Attraction'
  icon: string                  // icon name or SVG path
  color: string                 // module accent color
  isUnlocked: (userId: string) => Promise<boolean>
  getProgress: (userId: string) => Promise<ModuleProgress>
  getDailyCheckIn: (userId: string) => Promise<DailyCheckIn | null>
  submitDailyCheckIn: (userId: string, data: DailyCheckInData) => Promise<void>
  getStreakData: (userId: string) => Promise<StreakData>
  getOnboardingStatus: (userId: string) => Promise<OnboardingStatus>
  getModuleSections: () => ModuleSection[]
  routes: RouteObject[]         // React Router route definitions
}
```

**Path Aliases** (`tsconfig.json`):
```json
"paths": {
  "@shared/*": ["./src/shared/*"],
  "@modules/*": ["./src/modules/*"]
}
```

**ESLint + Prettier**: Standard React TypeScript rules. No-unused-vars, no-explicit-any, consistent-return enforced.

## UX & Content Notes

No user-facing impact at this stage. The scaffold enables all subsequent phases.

## Acceptance Criteria

- [ ] `npm run dev` starts the Vite dev server without errors
- [ ] `npm run build` produces a dist/ folder with a valid `manifest.webmanifest`
- [ ] TypeScript compiles with `tsc --noEmit` without errors
- [ ] `PIESModuleInterface` is defined and exported from `src/shared/types/`
- [ ] Folder structure matches the spec above
- [ ] Path aliases `@shared/` and `@modules/` resolve correctly in VS Code and at build time
- [ ] ESLint runs without errors on the initial scaffold

## Source Reference

Architecture: React + Vite PWA chosen for mobile-first installability. TypeScript for type safety across the module registry pattern.
