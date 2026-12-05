# Launch Cake — Backend & Pages Plan (MVP → v1)

Companion to [`SPEC.md`](SPEC.md). This plan turns the prototype into a real, multi-user app.

---

## 1. Stack

| Concern | Choice | Why |
|---|---|---|
| App | **Next.js (App Router) + TypeScript** | Pages + API route handlers + server actions in one codebase |
| 3D | **react-three-fiber + drei**, GLTFLoader | Port of `prototype/` cake code as a reusable `<Cake />` component |
| DB / Auth / Storage / Realtime | **Supabase** (Postgres, magic-link auth, Storage buckets, Realtime channels) | One service covers four needs; Row Level Security (RLS) for per-member access |
| Background jobs | `jobs` table + worker route run by **Vercel Cron / Supabase pg_cron** every minute | Meshy polling, emails, reward fulfilment; no extra infra for MVP |
| Email | **Resend** (React Email templates) | Invites, reminders, "your slice is ready" |
| Hosting | **Vercel** (app) + Supabase (data) | Preview deploys per PR |
| Validation | **Zod** shared between client and server | One schema per payload |
| Tests | Vitest (unit), Playwright (end-to-end), SQL tests for RLS | |

> The MVP is a standalone web app. A ServiceNow edition is planned as a future iteration (milestone M7).

---

## 2. Repo layout

```
launch-cake/
├─ docs/                  SPEC.md, MVP_PLAN.md
├─ prototype/             existing single-file prototype (reference)
├─ web/                   Next.js app
│  ├─ app/
│  │  ├─ (marketing)/page.tsx
│  │  ├─ login/  auth/callback/
│  │  ├─ dashboard/
│  │  ├─ events/new/
│  │  ├─ events/[eventId]/{page,team,cake,rewards,messages,launch,report}/
│  │  ├─ e/[slug]/{page,live,slice,watch}/
│  │  ├─ badge/[assertionId]/
│  │  └─ api/…            route handlers (section 5)
│  ├─ components/cake/    Cake.tsx, SliceView.tsx, Confetti.tsx, slicing.ts
│  ├─ lib/                supabase clients, zod schemas, meshy.ts, rewards/, email/
│  └─ jobs/               job handlers (meshy, email, launch, rewards)
└─ supabase/
   ├─ migrations/         SQL schema + RLS
   └─ seed.sql            demo event matching the prototype
```

---

## 3. Pages

```mermaid
flowchart LR
  L[/ Landing/] --> LG[/login/]
  LG --> D[/dashboard/]
  D --> N[/events/new/]
  N --> O[/events/:id overview/]
  O --> T[/team/] & C[/cake/] & R[/rewards/] & M[/messages/] & LA[/launch control room/]
  LA --> RP[/report/]
  INV((Invite email)) --> EH[/e/:slug member home/]
  EH --> LV[/e/:slug/live/]
  LV --> SL[/e/:slug/slice/]
  SL --> BV[/badge/:assertionId public/]
  W((Watch link)) --> WA[/e/:slug/watch/]
```

### Host pages
| Route | Purpose | Key components / data |
|---|---|---|
| `/` | Landing: what Launch Cake is, demo cake spinning, "Create an event" | Static, `<Cake demo />` |
| `/login` | Magic-link sign-in | Supabase Auth |
| `/dashboard` | Host's events with status chips (draft, open, launched), "New event" | `events` where host or co-host |
| `/events/new` | 3-step wizard: details → team → cake preset. Creates a draft | Server action `createEvent` |
| `/events/[id]` | Overview: countdown, checklist (same as prototype Launch tab), counts, share links | Aggregates |
| `/events/[id]/team` | Add/paste/CSV members, roles, invite status (sent/opened/joined), resend invite | `members`, `invites` |
| `/events/[id]/cake` | Designer (tiers, colours, topper, top text), logo/photo upload, Meshy panel with job status, GLB upload | `cake_designs`, `assets`, `meshy_jobs` |
| `/events/[id]/rewards` | Voucher/credit, badge designer, review questions + target system, per-member overrides | `reward_configs`, `reward_overrides` |
| `/events/[id]/messages` | All messages and shout-outs, hide/unhide, lock messages toggle | `messages`, `shoutouts` |
| `/events/[id]/launch` | Control room: live presence ("12 of 15 watching"), big **Cut the cake** button, auto-launch time | Realtime presence, `POST /launch` |
| `/events/[id]/report` | After launch: slices opened, vouchers claimed, reviews submitted + answers, export CSV | `slices`, `review_answers` |

### Member pages (invite-token access, no password)
| Route | Purpose |
|---|---|
| `/e/[slug]` | Event home: countdown, the cake (whole), post message (to everyone / one person), give a shout-out, see who's joined |
| `/e/[slug]/live` | The shared launch view: everyone watching sees the cut at the same moment, then is taken to their slice |
| `/e/[slug]/slice` | **My slice**: rotatable wedge, messages, shout-outs, voucher (reveal + claim), badge (download / add to GitHub / share to Teams), review ticket form |
| `/e/[slug]/watch` | Read-only live view for guests (no slice) |
| `/badge/[assertionId]` | Public badge verification page + Open Badges JSON link |

### Shared UI pieces
`<Cake design members launched />`, `<SliceView design index count />`, `<Countdown />`, `<MemberPicker />`, `<BadgePreview />`, `<ReviewForm />`, `<UploadDropzone />`, `<JobStatus />`.

---

## 4. Database (Supabase Postgres)

Tables from `SPEC.md` §4 plus:

```sql
events         (id, slug unique, name, starts_at, tz, description, status, host_id → auth.users,
                messages_locked bool, auto_launch bool, launched_at, created_at)
members        (id, event_id, user_id null → auth.users, name, email, role, joined_at,
                unique(event_id, email))
invites        (id, member_id, token_hash, sent_at, opened_at, expires_at)
cake_designs   (event_id pk, mode, tiers, colours jsonb, topper, top_text,
                logo_asset_id, photo_asset_id, glb_asset_id)
assets         (id, event_id, kind, storage_path, mime, bytes, created_by)
meshy_jobs     (id, event_id, kind, prompt, image_asset_id, status, meshy_task_ids jsonb,
                glb_asset_id, credits, error, created_at, updated_at)
reward_configs (event_id pk, voucher jsonb, badge jsonb, review jsonb)
reward_overrides (event_id, member_id, voucher_amount, note)
slices         (id, event_id, member_id unique, idx, voucher_code_enc, voucher_status,
                voucher_revealed_at, badge_assertion_id, ticket_number, ticket_external_ref, opened_at)
messages       (id, event_id, from_member, to_member null, body, hidden, created_at)
shoutouts      (id, event_id, from_member, to_member, body, created_at)
review_answers (slice_id, q_index, answer, submitted_at)
badge_assertions (id, slice_id, json jsonb, signed_jws, issued_at, revoked bool)
jobs           (id, type, payload jsonb, status, run_after, attempts, last_error)
audit_log      (id, event_id, actor, action, data jsonb, at)
```

**Event status machine:** `draft → open → live → launched → closed → purged`. `open` sends invites; `live` is set when the control room opens; `launched` is set once and is idempotent; `closed` is set by the host after exporting the data; a daily job moves events to `purged` 30 days after closing and deletes personal data (see `SPEC.md` §7).

**RLS rules (summary)**
- Host/co-host: full access to rows of their events.
- Member: read their event, members list (names only), non-hidden messages; insert messages/shout-outs while not locked; read **only their own** slice, voucher and review rows.
- Guest (watch link): read event name, design, launch state only.
- `jobs`, `audit_log`, encrypted voucher codes: service role only.

---

## 5. API (route handlers / server actions)

| Method & path | Who | Does |
|---|---|---|
| `POST /api/events` | host | Create draft event (+ default cake & rewards rows) |
| `PATCH /api/events/:id` | host | Update details/status |
| `POST /api/events/:id/members` | host | Add one or bulk (`[{name,email}]`), dedupe by email |
| `DELETE /api/events/:id/members/:mid` | host | Remove (blocked after launch) |
| `POST /api/events/:id/invites` | host | Queue invite emails (all or selected) |
| `GET /api/invite/:token` | public | Verify token → create session → redirect to `/e/:slug` |
| `POST /api/events/:id/assets` | host | Return signed upload URL (images ≤ 5 MB, GLB ≤ 30 MB) |
| `PUT /api/events/:id/cake` | host | Save design |
| `POST /api/events/:id/meshy` | host | Start Meshy job (text / image / retexture); enforce credit limit |
| `GET /api/meshy-jobs/:jid` | host | Job status for the panel |
| `PUT /api/events/:id/rewards` | host | Save reward config + overrides |
| `POST /api/events/:id/messages` | member | Post message (to all / one) |
| `PATCH /api/messages/:mid` | host | Hide/unhide |
| `POST /api/events/:id/shoutouts` | member | Post shout-out |
| `POST /api/events/:id/launch` | host | **Launch** (section 6) |
| `GET /api/events/:id/my-slice` | member | Slice payload: design, index, count, messages, rewards |
| `POST /api/slices/:sid/voucher/reveal` | member | Decrypt and return the code once; logs reveal |
| `POST /api/slices/:sid/review` | member | Save answers; queue push to ServiceNow/Jira/GitHub |
| `GET /api/events/:id/export` | host | Download all event data and the report (ZIP of CSV/JSON + photos) |
| `POST /api/events/:id/close` | host | Close the event (after export); schedules the purge 30 days later |
| `GET /api/badges/:aid` | public | Open Badges JSON (`.json`) and image (`.svg`/`.png`) |
| `POST /api/jobs/run` | cron (secret) | Run due jobs |

---

## 6. Key flows

### Launch (host presses *Cut the cake*)
1. In one transaction: check status is `live`/`open` and not already launched, set `launched_at = now() + 3s`, status `launched`.
2. Create one `slices` row per member (`idx` = order joined), ticket numbers `PREFIX-0001…`.
3. Broadcast on Realtime channel `event:{id}`: `{type:'launch', at: launched_at}`. Every client starts the animation at that server time, so all screens cut together.
4. Queue jobs: `issue_voucher` per slice, `issue_badge` per slice, `create_ticket` per slice (if target system set), `email_slice_ready` per member.
5. Return 200 even if jobs are pending; slice page shows "voucher on its way" until issued.

### Meshy generation
1. `POST /meshy` creates `meshy_jobs` row + `jobs` row (`meshy_start`).
2. Worker calls Meshy: text → `POST /openapi/v2/text-to-3d` (preview), on success → refine; image → `POST /openapi/v1/image-to-3d`.
3. Worker polls each minute (`meshy_poll`) until `SUCCEEDED`/`FAILED`; downloads GLB to Storage, sets `cake_designs.mode = 'glb'`.
4. Host page subscribes to job row changes via Realtime → progress UI.
5. Limits: N generations per event, daily credit cap, cache by prompt hash.

### Member access
Invite email → `/api/invite/:token` (hashed token, expires after the event + 30 days) → Supabase session tied to `members.user_id` → `/e/:slug`.

---

## 7. Security & privacy checklist
- Meshy, gift-card and ticketing keys server-side only (env vars on Vercel).
- Voucher codes encrypted at rest (pgcrypto); revealed once, audited.
- RLS tests prove a member cannot read another member's slice.
- Upload limits and MIME checks; images re-encoded server-side.
- Rate limits on messages and launch.
- Profanity filter + host hide on messages.
- Retention: host exports the data, then closes the event; 30 days after closing a purge job deletes photos, messages, review answers and member details. Badges and aggregate totals are kept.
- Max 25 members per event, enforced in the API and the database.

---

## 8. Environment variables
```
NEXT_PUBLIC_SUPABASE_URL, NEXT_PUBLIC_SUPABASE_ANON_KEY, SUPABASE_SERVICE_ROLE_KEY
RESEND_API_KEY, EMAIL_FROM
MESHY_API_KEY
CRON_SECRET
VOUCHER_ENC_KEY
BADGE_SIGNING_KEY (Ed25519, for Open Badges 3.0)
# later: TREMENDOUS_API_KEY, SERVICENOW_INSTANCE/USER/PASS, JIRA_*, GITHUB_APP_*, MS_GRAPH_*
```

---

## 9. Milestones

| # | Milestone | Deliverables | Done when |
|---|---|---|---|
| **M1** | Foundations | `web/` scaffold, Supabase project, migrations + RLS, magic-link login, CI (lint, typecheck, tests), Vercel preview deploys | Host can sign in and see an empty dashboard |
| **M2** | Host setup | Wizard, overview, team (bulk + CSV), cake designer with uploads (port of prototype → `<Cake />`), rewards page | Host builds a full event like the prototype, persisted |
| **M3** | Members | Invite emails, invite-token login, member home, messages + shout-outs with Realtime, host moderation | Two browsers see each other's messages live |
| **M4** | Launch | Control room with presence, synced launch broadcast, slice generation, slice page, review form, badge SVG/PNG + verify page, demo voucher codes, "slice ready" email, report page | End-to-end Playwright test: create → invite → message → launch → open slice → submit review |
| **M5** | Meshy | Job worker, text/image-to-3D, GLB storage, clipping-plane slicing in `<SliceView />`, credit limits | Prompt → generated cake → sliced at launch |
| **M6** | Real rewards & integrations | Gift-card provider (sandbox first), Open Badges 3.0 signing, ticket push (ServiceNow Table API, Jira, GitHub Issues), Teams Adaptive Card | Rewards arrive outside the app |
| **M7** | ServiceNow edition *(future iteration)* | See section 11 | A go-live in ServiceNow can run its cake end to end |

---

## 11. Future iteration: ServiceNow edition (M7)

Bring Launch Cake to teams that run their go-lives in ServiceNow, keeping the web app for the 3D cake and slices.

- **Scoped app** (`x_launch_cake`) with tables for events, members, messages, shout-outs and review tasks; the host manages events from ServiceNow.
- **Trigger from a release**: a launch event can be created from a Change Request or Release record, with the team pre-filled from the assignment group or project members.
- **Review tickets as native tasks**: each slice's review becomes a task assigned to the member, and answers flow back into a retro report.
- **Badges and kudos**: surface badges on the member's profile and post shout-outs to an Employee Center or Teams channel.
- **Sync with the web app** over a REST API (Scripted REST in ServiceNow ↔ Launch Cake API), so the web app stays the place where the cake is cut and slices are opened.
- **Packaging**: deliver as an update set or app repo, with an optional Store listing later.

---

## 10. First tasks (M1 backlog)
1. `npx create-next-app web --ts --app --eslint`; add Tailwind, Zod, supabase-js, @react-three/fiber, @react-three/drei.
2. `supabase init`; write `0001_schema.sql` and `0002_rls.sql`; `seed.sql` with the Phoenix demo event.
3. Supabase server/browser client helpers; middleware for auth on `/dashboard` and `/events/*`.
4. `/login` + `/auth/callback`; `/dashboard` lists events.
5. GitHub Actions: install, lint, typecheck, Vitest, Supabase RLS tests.
6. Port `prototype/` cake build + slicing into `web/components/cake/` with a Storybook-style demo page.
