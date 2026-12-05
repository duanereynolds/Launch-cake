# Launch Cake — Product Spec (v0.1)

> Celebrate a go-live by cutting a 3D cake together. Everyone on the team gets a
> digital slice carrying their reward, a badge, a review ticket and the messages
> their teammates left for them.

## 1. The idea in one flow

1. **Create the event** – name, date/time, host, description (e.g. "Project Phoenix go-live, Fri 5pm").
2. **Register the team** – names + emails (typed, pasted as a list, or imported later from Teams / Entra ID / a CSV).
3. **Design the cake** – tiers, colours, topper, logo and photos wrapped onto the cake, text on top.
   Optional: **generate a bespoke 3D cake with Meshy** from a prompt or from an uploaded image.
4. **Choose the rewards** that come with every slice:
   - 💷 **Voucher or credit** (monetary value, provider, expiry)
   - 🏅 **Badge** – usable in-app, on a GitHub profile/README, and in Teams
   - 📝 **Review ticket** – a project review / feedback task with set questions
   - 🌟 **Shout-outs** – call out a teammate; it lands on their slice
5. **Messages** – team members add messages before or during the launch, to everyone or to one person.
   Each message is attached to the recipient's slice.
6. **Launch!** – at the event the host hits *Cut the cake*: the topper lifts off, the cake splits into one
   slice per member, confetti, and every member receives their slice (in-app, email, Teams card).

## 2. Roles

| Role | Can do |
|---|---|
| **Host** (event creator) | Everything: event, team, cake, rewards, launch, reset |
| **Co-host** (optional) | Edit cake & messages, trigger launch |
| **Member** | Post messages & shout-outs, view own slice after launch, claim rewards, complete review ticket |
| **Guest viewer** | Watch the live launch (read-only link) |

## 3. Features

### 3.1 Event
- Name, date/time (with timezone), host, description, optional project link (repo, ServiceNow release, Jira epic).
- Countdown on the event page; optional reminders (T-1 day, T-1 hour) to post messages.
- States: `draft → open_for_messages → live → launched → archived`.

### 3.2 Team registration
- Add one by one, bulk paste (`Name, email` per line), CSV upload.
- Later: import from a Teams channel / Entra ID group; invite emails with a magic link (no passwords).
- Each member gets a personal link to post messages and, after launch, to open their slice.

### 3.3 Cake designer
**Built-in procedural cake (default, instant, free)**
- 1–3 tiers, frosting / sponge / cream / piping colours, topper (rocket, candles, none).
- Logo + photo uploads are wrapped around the sides and printed on the top tier.
- Slices are cut procedurally, so each slice has real cut faces with sponge and cream layers.

**Meshy-generated cake (premium)**
- *Text to 3D*: prompt such as "three-tier cake shaped like a rocket launch pad, neon icing".
  Meshy's flow is two-stage: a **preview** task (`POST /openapi/v2/text-to-3d`, `mode: preview`),
  then a **refine** task (`mode: refine`, `preview_task_id`) that adds textures; poll until `SUCCEEDED`,
  download the GLB.
- *Image to 3D*: upload a sketch or photo of the cake you want (`POST /openapi/v1/image-to-3d`).
- *Retexture*: keep the mesh, change the icing using a prompt or the uploaded logo as a style image.
- Tasks are asynchronous and take minutes, so the backend runs them as background jobs and notifies the host.
- The API key lives **server-side only**; the browser never sees it.
- Any GLB (Meshy or hand-made) is sliced at runtime with clipping planes – one wedge per member.
- Cost control: credits per event, max generations per host per day, cache by prompt hash.

### 3.4 Rewards
| Reward | MVP | Production |
|---|---|---|
| Voucher / credit | Amount, currency, provider note, generated code shown on slice | Real codes via a gift-card API (e.g. Tremendous, Tango Card, Amazon Incentives) or internal credit ledger; approval step and budget cap |
| Badge | SVG + PNG download, markdown snippet for GitHub README | Verifiable **Open Badges 3.0** credential (signed JSON-LD) with a public verify URL; Teams profile/Viva shout-out; in-app trophy shelf |
| Review ticket | Ticket ID + questions, answered on the slice | Push to the team's tracker: ServiceNow (Table API record), Jira, GitHub Issue or Azure Boards; results roll up into a retro report |
| Shout-outs | Text from one member to another, shown on recipient's slice | Reactions, Teams post, include in retro report |

Rewards can be mixed: each event picks one or more, and the host can override per member (e.g. bigger voucher for the release manager).

### 3.5 Messages
- From a member to **everyone** or to **one member**; optional emoji / GIF / photo.
- Accepted before and during launch (host can lock after).
- On each slice: messages addressed to that member + messages to everyone.
- Moderation: host can hide a message; profanity filter.

### 3.6 Launch event
- Host presses **Cut the cake** (or it auto-fires at the event time).
- Live mode: everyone on the event link sees the same animation (WebSocket / realtime channel).
- Each member's slice becomes clickable; delivered by email + Teams Adaptive Card with a link.
- Post-launch: slice page stays available; review tickets tracked to completion.

### 3.7 Slice page (what a member gets)
- Their wedge of the 3D cake (rotatable), slice number, event name.
- Messages and shout-outs for them.
- Voucher code / credit with claim button.
- Badge with download / "add to GitHub" / "share to Teams".
- Review ticket with questions and submit.

## 4. Data model

```
Event        id, name, starts_at, tz, host_id, description, status, project_link, created_at
Member       id, event_id, name, email, role(host|cohost|member), invite_token, joined_at
CakeDesign   id, event_id, mode(procedural|glb), tiers, colours{frosting,sponge,cream,piping},
             topper, top_text, logo_asset_id, photo_asset_id, glb_asset_id, meshy_task_id
Asset        id, event_id, kind(logo|photo|glb|badge), url, mime, bytes, created_by
MeshyJob     id, event_id, type(text|image|retexture), prompt, status, preview_task_id,
             refine_task_id, glb_asset_id, credits_used, error
RewardConfig id, event_id, voucher{on,amount,currency,kind,provider}, badge{on,title,colour,icon},
             review{on,questions[],ticket_prefix,target_system}
Slice        id, event_id, member_id, index, voucher_code, voucher_status, badge_assertion_url,
             ticket_id, ticket_external_ref, opened_at
Message      id, event_id, from_member_id, to_member_id|null(=all), body, media_asset_id, hidden, created_at
ShoutOut     id, event_id, from_member_id, to_member_id, body, created_at
ReviewAnswer id, slice_id, question_index, answer, submitted_at
```

## 5. Suggested architecture

- **Front end**: Next.js (or SvelteKit) + three.js / react-three-fiber for the cake; GLTFLoader for Meshy models.
- **Backend**: API routes + Postgres (Supabase gives auth, storage and realtime in one).
- **Jobs**: queue for Meshy tasks, reward fulfilment and notification sends.
- **Realtime**: Supabase Realtime / Pusher channel per event for the synchronised cut.
- **Integrations**: Meshy API, gift-card provider, Microsoft Graph (Teams cards), GitHub (badge commit / issue),
  ServiceNow Table API (review ticket as a task record).
- **Security**: magic-link auth; members only see their own slice; secrets server-side; signed badge assertions;
  voucher codes revealed once and audited.

## 6. Roadmap

| Phase | Scope |
|---|---|
| **0 – Prototype** (this repo, `prototype/`) | Single-page demo, local storage only, procedural cake, GLB upload + slicing, simulated Meshy, rewards & messages UI |
| **1 – MVP** | Real backend, magic-link invites, email delivery of slices, shared live launch, procedural cake |
| **2 – Meshy** | Text/Image-to-3D jobs, GLB storage, slicing of generated models, credit limits |
| **3 – Rewards for real** | Gift-card API, Open Badges 3.0, ticket push to ServiceNow / Jira / GitHub |
| **4 – Teams & polish** | Teams app + Adaptive Cards, retro report, templates, analytics |

## 7. Product decisions (settled 2026-12-05, issue #1)

| Question | Decision | What it means for the build |
|---|---|---|
| Who funds and approves vouchers? | **The host's budget; the host approves.** | Before launch the host sees the total (members × amount + overrides) and confirms it. No separate approver in v1. |
| Is the review required to unlock the voucher? | **The host chooses per event.** | A "Require review before voucher" toggle on the rewards page. When on, the voucher stays locked on the slice until the review is submitted. |
| Can members see other people's slices and messages? | **Own slice, plus a public wall.** | Each slice and its rewards are private to its owner. Messages sent to everyone, and shout-outs, appear on a team wall all members can see. Messages to one person stay private. |
| One cake per event or per sub-team? | **One cake per event.** | Sub-team cakes may come later. |
| How long is data kept after the event? | **30 days after the event is closed.** | The host can export all event data and the report, then close the event. 30 days after closing, photos, messages, review answers and the member list are deleted. Badges and aggregate totals stay. |
| Max team size | **25 members per event.** | Enforced on the team page and the API. Revisit after the 3D performance spike (#11). |
