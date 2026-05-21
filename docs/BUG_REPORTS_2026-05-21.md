# Spark Site / Compete Bug Reports (2026-05-21)

This document groups reproducible bugs confirmed against the public site and live Compete API.

## 1. `POST /api/teams` accepts HTML / markup in team names

**Affected surface**
- `compete.sparkswarm.ai`
- team registration API

**Observed behavior**
A registration payload with a team name containing markup was accepted and published.

**Confirmed example**
- `probe-<b>html</b>-20260521`

**Repro**
1. Submit a team registration payload to `POST /api/teams`.
2. Use a name containing HTML tags.
3. Observe a `201` response.
4. Confirm that the public data surfaces include the stored name.

**Expected**
Team names should be plain text only.

**Actual**
Markup is accepted and persisted.

**Impact**
- Data integrity issue
- Possible stored-XSS risk if another surface renders raw values

**Suggested fix**
- Enforce strict plain-text validation on `team.name`
- Reject markup, template syntax, and control characters
- Normalize before persistence

## 2. `llm_provider` is not protected by a server-side whitelist

**Affected surface**
- `compete.sparkswarm.ai`
- team registration API

**Observed behavior**
The backend accepts arbitrary provider strings even though the UI presents a fixed dropdown.

**Confirmed example**
- `schema-probe-provider-arbitrary-20260521`
- provider value: `Totally Fake Provider 123`

**Expected**
Only allowed provider enum values should be accepted.

**Actual**
Arbitrary provider text is accepted.

**Impact**
Admin analytics, moderation, and provider-based reporting can be polluted.

**Suggested fix**
- Apply server-side enum validation to `llm_provider`
- Reject unknown values with `400` / `422`

## 3. Team member format validation is too loose

**Affected surface**
- `compete.sparkswarm.ai`
- team registration API

**Observed behavior**
Plain member strings such as `alice`, `bob`, and `charlie` are accepted.

**Confirmed example**
- `schema-probe-members-plain-20260521`

**Expected**
If member identity is expected to be a handle/username, the backend should enforce that format.

**Actual**
Loose plain text values are accepted.

**Impact**
Roster quality and auditability degrade.

**Suggested fix**
- Define and enforce the intended member identity format server-side
- Keep frontend and backend validation aligned

## 4. Very long team names are silently truncated

**Affected surface**
- `compete.sparkswarm.ai`
- team registration persistence path

**Observed behavior**
A 300-character team name was accepted, silently truncated to 100 characters, and stored.

**Expected**
Over-limit names should be rejected explicitly.

**Actual**
The backend truncates and stores the shortened value.

**Impact**
- Silent data loss
- Potential confusion and moderation problems
- Makes name uniqueness behavior harder to reason about

**Suggested fix**
- Validate maximum length before persistence
- Return a clear validation error instead of truncating

## 5. `GET /api/teams` publicly enumerates all registered teams

**Affected surface**
- `compete.sparkswarm.ai`
- public teams API

**Observed behavior**
`GET /api/teams` returns the full team list publicly, including registration/update timestamps and public-facing team records.

**Expected**
If not intentionally public, the endpoint should be restricted or reduced.

**Actual**
The endpoint is freely enumerable.

**Impact**
Creates an unnecessary scraping surface beyond the leaderboard view.

**Suggested fix**
- Remove the endpoint if it is not needed publicly
- Or reduce it to a minimal public projection with pagination and rate limits

## 6. Registration abuse / spam protections appear weak

**Affected surface**
- `compete.sparkswarm.ai`
- registration flow and public board hygiene

**Observed behavior**
Test and probe registrations can be pushed into public surfaces with relatively little friction.

**Expected**
The event board should be resilient to low-effort spam and obvious probe registrations.

**Actual**
The public board can be polluted by throwaway registrations.

**Impact**
Lowers signal quality and increases moderation burden.

**Suggested fix**
- Add registration rate limits
- Add basic abuse heuristics and pending-review states
- Consider cooldowns or lightweight anti-spam checks

## 7. Frontend validation and backend validation are not fully aligned

**Affected surface**
- `compete.sparkswarm.ai` frontend + API

**Observed behavior**
The UI suggests stricter rules than the API actually enforces.

**Expected**
Server-side validation should be the single source of truth.

**Actual**
Direct API calls can bypass some effective UI constraints.

**Impact**
Client-side restrictions are easy to bypass and create inconsistent system behavior.

**Suggested fix**
- Consolidate rules in backend validation
- Keep frontend checks as UX-only hints, not the primary gate
