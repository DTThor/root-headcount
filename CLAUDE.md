# Root Financial — Advisory Headcount Planner

## What this is
A single-file web app for tracking and planning the advisory team headcount at Root Financial Partners. It shows current team structure across pods (Banyan, Aspen, Oak, Canopy, Vista), supports a projected view with change events, and surfaces hiring signals automatically.

**Live URL:** https://dtthor.github.io/root-headcount/  
**GitHub repo:** https://github.com/dtthor/root-headcount  
**Supabase project:** https://tesptjkkoaiahfddxmhi.supabase.co  

---

## Files
- `index.html` — the whole app. Edit this file directly. It is also the deployed file.
- `favicon.png` — site icon
- `CLAUDE.md` — this file

There is no separate dev copy. After every change, commit and push to `main`. Pages redeploys in about a minute.

The file is large because the three Sailec font files are embedded as base64 (lines of about 117,000 characters near the top). Never print or read those lines in full. Use `cut -c1-200` when grepping.

---

## Tech stack
- **Frontend:** Single-file HTML/CSS/JS (no build step, no framework)
- **Backend:** Supabase Postgres — single JSON blob in `headcount_state` table, row `id='main'`, column `data`. Everything lives in this blob: people, events, notes, dismissed signals, and photos.
- **Auth:** Supabase Google OAuth, restricted to `@rootfinancialpartners.com` accounts
- **Realtime:** Supabase Realtime subscription for live multi-tab sync
- **Hosting:** GitHub Pages (auto-deploys from `main` branch)

---

## Architecture

### State
```js
state = {
  people: [...],        // all people (base, unmodified by events)
  events: [...],        // change events (promotions, hires, departures, team moves)
  photoOverrides: {},   // { personId: base64JPEG } — custom photos
  lastSaved: null       // ISO timestamp, used for realtime conflict detection
}
```

### Key functions
- `getVisiblePeople()` — applies events up to the current cutoff date; returns the "as of now" or "as of projected date" view of people
- `computeNeededNext(allPeople)` — returns hiring signal triggers (see Upcoming tab)
- `migrateState(s)` — data migrations run on every load. It converts any leftover `AFA1`/`AFA2` roles to `AFA` and `FA` roles to `LFA` on people and events, and the app saves the result once.
- `loadState()` — loads from Supabase only. On failure it throws, the app shows a banner, and `saveState()` refuses to write (`window._loadFailed`). There is no seed or localStorage fallback on load, because stale data could overwrite the real row.
- `saveState()` — saves to Supabase and localStorage
- `render()` — full re-render of current tab
- `subscribeToRealtime()` / `unsubscribeRealtime()` — manages the Supabase realtime channel

### Auth flow
- `applyAuthUser(user)` — UI updates only (user pill, show app). Safe inside `onAuthStateChange`.
- `loadAndRender()` — loads data + renders. **Never call from inside `onAuthStateChange`** (causes Supabase internal deadlock).
- `getSession()` is the reliable trigger for initial data load on page open.
- `SIGNED_IN` event (re-login) defers `loadAndRender()` via `setTimeout(..., 0)`.

---

## Roles & structure
| Role | Description |
|------|-------------|
| SA   | Senior Advisor — pod leader |
| LFA  | Lead Financial Advisor |
| AFA  | Associate Advisor (one level; the former AFA1 and AFA2 were merged in Dec 2026) |
| CSC  | Client Service Coordinator |
| CSA  | Client Service Associate |

**Support relationships:** stored as `supportsIds` array on each person. SA/LFA have empty `supportsIds` (they're the ones supported).

---

## Features

### Views
- **Current** — team as of today
- **Projected** — team as of a chosen future date (applies upcoming events)

### Tabs
- **Overview / Upcoming** — Overview shows pod stats; Upcoming shows hiring signals
- **Teams** — pod-by-pod breakdown with support relationships
- **Changes** — timeline of all planned change events

### Change event types
- `promotion` — role change (with criteria tracking per role)
- `new_hire` — incoming person (stored on event, not in people array until start date)
- `departure` — person leaving
- `team_move` — person changing pods

### Upcoming (hiring signal triggers)
1. No CSCs on the team
2. CSC/CSA supporting more than 4 pods
3. AFA leaving a pod (promotion out, team move, departure) leaving an LFA without AFA support
4. LFA with ≥$50M AUM and no AFA support

### Promotion criteria
Each role transition has tracked criteria checkboxes stored on the person object under `criteria` (keyed by criterion, not by transition).  
**AFA → LFA** is the only promotion path. There is no FA role (retired Dec 2026; former FAs became LFAs). It has 7 criteria, tracked for every AFA: CFP certification complete (`cfp_cert`), 24+ months in advisory role (`months_24`), Mock Sequoia Assessment, Senior Advisor sign-off, Investment Capstone, CSAT 4.75+, and 6 weeks training a replacement.
Keys from retired criteria (`cfp_exam`, `months_12`, `client_commit`, `assoc_transitioned`, `aum_10m`) may still sit in old records. They are ignored.

AUM is tracked for LFAs only. The $50M threshold means an LFA qualifies for a dedicated AFA.

### Photos
- Stored as base64 JPEG in `state.photoOverrides[personId]`, in the database only. `PHOTO_DATA`, `INITIAL_PEOPLE` and `INITIAL_EVENTS` are intentionally empty in the source.
- Center-cropped to 128×128 at 0.88 quality via canvas
- `pendingPhoto` pattern: photo changes are buffered locally and only written to state on Save

---

## Supabase setup notes
- RLS is **enabled** on `headcount_state`. Policies `headcount_domain_select`, `_insert` and `_update` allow only authenticated users with a verified `@rootfinancialpartners.com` email. No delete policy. The `anon` role has no access. Signed-out requests return error 42501.
- Everyone at Root can edit the whole blob. There are no per-role permissions yet.
- Google OAuth consent screen is set to Internal in Google Cloud.
- Google OAuth is enabled in the Supabase dashboard
- Redirect URLs must include `https://dtthor.github.io/root-headcount/`
- Google Cloud Console OAuth client must have `https://tesptjkkoaiahfddxmhi.supabase.co/auth/v1/callback` as an authorized redirect URI

---

## Known patterns / gotchas
- **Never call `loadState()` inside `onAuthStateChange` callback** — causes a Supabase internal deadlock where the API call never resolves
- **`openPersonModal`** reads from `getVisiblePeople()` not `state.people`, so it shows post-event state (e.g. Cassie after her promotion)
- **Incoming people** (new_hire events with future dates) have full edit parity with regular people — criteria and AUM stored on the event object itself
- **`DOMContentLoaded render()` was removed** — render only fires after auth + data load completes

---

## Security rules (this repo is public)
- Never put names, photos, AUM, compensation or any other roster data in the source. It belongs in the database.
- The Supabase anon key in the source is public by design and safe only because RLS is on. Never add the `service_role` key anywhere in this repo.
- The login screen check in `applyAuthUser` is a convenience. The real protection is the RLS policies. Do not weaken them.
- Before any change to Supabase policies or auth, test signed out with curl using the anon key. Expect a permission denied error.

## Pending / possible future work
- Remove debug `[auth]` and `[loadState]` console.log statements once auth is stable
- Consider adding role for the Growth team (currently separate from advisory)
