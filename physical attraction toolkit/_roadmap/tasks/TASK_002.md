# TASK_002: PocketBase Configuration & Auth

**Phase**: PHASE_01 — Foundation & Module Architecture
**Category**: API/Auth
**Priority**: Critical
**Estimated Effort**: 2–4 hours
**Depends On**: TASK_001 (Docker — PocketBase container running)

---

## Description

Configure PocketBase, initialize the admin account, enable email+password authentication, and establish the client-side PocketBase connection. Document the auth flow and define the collection access rules enforcement strategy.

## Implementation Notes

**PocketBase Initial Setup** (one-time, via admin UI):
- First boot: visit `http://localhost:8090/_/` (dev) or `https://pies.nexmolab.us/_/` (prod)
- Create admin account (use a strong password — store in a password manager, not in `.env`)
- Authentication → Settings: confirm email/password is enabled for the `users` collection
- Enable email verification: required before first login
- Set application name: "Your Best Self"
- Site URL: `http://localhost:5173` (dev), `https://pies.nexmolab.us` (prod)
- Redirect URLs: add both `http://localhost:5173` and `https://pies.nexmolab.us`

**PocketBase Client Setup** (`src/shared/pocketbase/client.ts`):
```typescript
import PocketBase from 'pocketbase'
const pb = new PocketBase(import.meta.env.VITE_POCKETBASE_URL)
pb.autoCancellation(false)  // prevent race conditions in React StrictMode
export default pb
```

**Auth Flow**:
1. User visits app → check session via `pb.authStore.isValid`
2. No session → redirect to `/login`
3. User registers → `pb.collection('users').create({ email, password, passwordConfirm, name })`
4. Verification email sent → user clicks link → email verified
5. User signs in → `pb.collection('users').authWithPassword(email, password)` → token stored automatically in `pb.authStore` (localStorage)
6. Session expiry → PocketBase client silently auto-refreshes token
7. Manual logout → `pb.authStore.clear()` → redirect to `/login`

**Auth Helper** (`src/shared/auth/useAuth.ts`):
- Custom React hook exposing: `user`, `isValid`, `loading`, `signIn()`, `signUp()`, `signOut()`
- Listens to `pb.authStore.onChange((token, model) => {...})` for real-time session updates

**Access Rules Strategy** (document now, implement in TASK_005/TASK_006/TASK_047):
- All collections have a `user` relation field (→ `users` collection) marked as required
- Default List/Search rule: `@request.auth.id = user.id`
- Default View rule: `@request.auth.id = user.id`
- Default Create rule: `@request.auth.id = user.id`
- Default Update rule: `@request.auth.id = user.id`
- Default Delete rule: `@request.auth.id = user.id`
- No collection is ever queryable without an authenticated session

## UX & Content Notes

Login screen: minimal and clean. Label: "Sign in to Your Best Self". No third-party OAuth for now (email+password only). "Forgot password" → PocketBase password reset email flow.

## Acceptance Criteria

- [ ] PocketBase admin UI is accessible and admin account is created
- [ ] User can register with email + password
- [ ] Verification email is received and clicking it verifies the account
- [ ] `pb.authStore.isValid` returns `true` after a successful login
- [ ] Token auto-refresh happens transparently (verify token refreshes before expiry)
- [ ] Unauthenticated requests to any collection return 0 records (access rules block access)
- [ ] `pb.authStore.clear()` clears the session and the user is redirected to login

## Source Reference

PocketBase docs: Authentication, Collection access rules. Security requirement: user data is sensitive marriage/personal content — strict auth is non-negotiable.
