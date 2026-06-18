# TASK_004: Module Registry & Routing Architecture

**Phase**: PHASE_01 — Foundation & Module Architecture
**Category**: Logic
**Priority**: Critical
**Estimated Effort**: 3–4 hours
**Depends On**: TASK_003 (scaffold, PIESModuleInterface)

---

## Description

Build the module registry system that allows PIES modules to register themselves dynamically, and generates app routes from registered modules. This architecture must allow adding I, E, S modules in the future with zero changes to shared code.

## Implementation Notes

**Module Registry** (`src/modules/_registry/moduleRegistry.ts`):
```typescript
// Central registry — modules self-register
const registry = new Map<string, PIESModuleInterface>()

export function registerModule(module: PIESModuleInterface) {
  registry.set(module.id, module)
}

export function getRegisteredModules(): PIESModuleInterface[] {
  return Array.from(registry.values())
}

export function getModule(id: string): PIESModuleInterface | undefined {
  return registry.get(id)
}
```

**Module Registration** (`src/modules/_registry/registeredModules.ts`):
```typescript
// Import and register all available modules here
import { PhysicalModule } from '@modules/physical'
registerModule(PhysicalModule)
// Future: registerModule(IntellectualModule)
// Future: registerModule(EmotionalModule)
// Future: registerModule(SpiritualModule)
```

**Physical Module Export** (`src/modules/physical/index.ts`):
```typescript
export const PhysicalModule: PIESModuleInterface = {
  id: 'physical',
  displayName: 'Physical Attraction',
  icon: 'body',
  color: '#1a6b5e',
  routes: physicalRoutes,
  isUnlocked: async () => true,  // Physical is always unlocked
  getProgress: async (userId) => { /* query PocketBase */ },
  // ... implement full interface
}
```

**App Router** (`src/router.tsx`):
```typescript
// Generate routes dynamically from registry
const moduleRoutes = getRegisteredModules().flatMap(m => m.routes)

const router = createBrowserRouter([
  { path: '/login', element: <LoginPage /> },
  {
    path: '/',
    element: <AuthGuard><AppShell /></AuthGuard>,
    children: [
      { index: true, element: <Navigate to="/physical" replace /> },
      ...moduleRoutes,
    ]
  }
])
```

**Physical Module Routes** (`src/modules/physical/routes.tsx`):
```typescript
export const physicalRoutes: RouteObject[] = [
  { path: 'physical', element: <PhysicalHome /> },
  { path: 'physical/onboarding', element: <PhysicalOnboarding /> },
  { path: 'physical/assessment', element: <PhysicalAssessment /> },
  { path: 'physical/daily', element: <DailyPiesBites /> },
  { path: 'physical/food', element: <FoodSection /> },
  // ... all physical routes
]
```

**`AuthGuard`** (`src/shared/auth/AuthGuard.tsx`):
- Wraps all module routes
- Checks session via `useAuth()`
- If no session: redirect to `/login`
- If session loading: show spinner
- If session valid: render children

## UX & Content Notes

The navigation shell bottom tabs read from the registry to know which modules to show and whether they're locked. Locked modules show a lock icon. Tapping a locked module shows "Coming Soon — unlock in a future update."

## Acceptance Criteria

- [ ] `registerModule(PhysicalModule)` adds the module to the registry
- [ ] Physical module routes (`/physical/*`) are accessible after login
- [ ] Adding a second module to `registeredModules.ts` automatically adds its routes and nav tab without any other changes
- [ ] `AuthGuard` redirects unauthenticated users to `/login` for all module routes
- [ ] The Physical module correctly implements all `PIESModuleInterface` methods
- [ ] TypeScript confirms `PhysicalModule` satisfies `PIESModuleInterface` at compile time

## Source Reference

Architecture decision: Module Registry pattern chosen so future PIES modules (I, E, S) can be added without modifying the shared app shell. Zero cross-module imports enforced.
