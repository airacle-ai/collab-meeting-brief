# Collab V0 Work Document

Updated: 2026-06-12

## 1. Document Purpose

This document summarizes how Collab V0 was made, what technical path it follows, how staging is operated, and how the current build should be accepted. It consolidates the product direction, engineering setup, staging operations manual, and acceptance checklist into one handoff document.

Collab V0 is not positioned as an open self-serve marketplace. The current V0 is an Admin-driven creator collaboration operating system: Airacle operators manage clients, campaigns, creators, matching, status movement, and activity audit records.

## 2. Current Staging Entry

- Staging Admin URL: `https://airacle-collab-web.aitist-dev.workers.dev/admin`
- Worker: `airacle-collab-web`
- Database: Cloudflare D1 `airacle-collab`
- D1 database ID: `2239e208-6f68-434b-ae66-db1e244d3eff`
- Health endpoint: `https://airacle-collab-web.aitist-dev.workers.dev/api/staging/health`
- PR: `https://github.com/airacle-ai/Collab/pull/10`

Latest verified staging health at the time of handoff:

```text
ok=true
database.source=d1
campaigns=14
creators=31
matches=25
brandClients=3
teamMembers=5
activityLogs=4
googleConfigured=true
adminAllowlistConfigured=true
```

## 3. Product Scope For V0

### Included

- Google login with allowlist/invite gate.
- Admin workspace.
- Brand Client management.
- Campaign creation, editing, publishing, draft saving, close/archive/delete rules.
- Campaign Management list with status tabs, filters, pagination, detail modal, duplicate, edit, close, delete.
- Creator Pipeline with CSV import, real D1 creator data, batch match/reject, creator editing.
- Campaign Match Board with manual creator add, status advance/retract, reject/restore.
- Team Members management for admin/operator access.
- Activity Logs for major admin actions.
- Staging health and smoke tests.
- Playwright browser E2E for staging readiness.
- Operations manual and acceptance checklist.

### Intentionally Excluded From V0

- Advertiser self-serve portal.
- Open creator registration.
- Payments, contracts, invoices, and settlement workflows.
- Social platform OAuth ingestion.
- AI review/scoring automation.
- Complex multi-tenant permission model.
- Automatic email, WhatsApp, or Telegram notification sending.

## 4. Technical Mainline

### Application

- Framework: Next.js App Router + TypeScript.
- Runtime/deployment: Cloudflare Workers through OpenNext Cloudflare.
- UI: React components in `apps/web/src/components`.
- Main shell: `apps/web/src/components/app-shell.tsx`.
- Primary screens:
  - `admin-overview.tsx`
  - `brand-clients.tsx`
  - `campaign-create.tsx`
  - `campaign-management.tsx`
  - `creator-pipeline.tsx`
  - `match-board.tsx`
  - `team-members.tsx`

### Authentication

- Auth library: Auth.js / NextAuth.
- Provider: Google OAuth.
- Config entry: `apps/web/src/lib/auth/config.ts`.
- Admin gate: `apps/web/src/lib/auth/guard.ts`.
- Access source:
  - Worker secrets: `AUTH_ADMIN_EMAILS`, `AUTH_OPERATOR_EMAILS`, `AUTH_CREATOR_EMAILS`.
  - D1 table `team_members` for admin/operator access.
  - D1 table `creator_profiles` for invite-based creator access.

Google login does not equal open registration. Every login must resolve to an approved admin/operator or creator invite.

### Database

- Database: Cloudflare D1.
- Schema ORM: Drizzle.
- Schema file: `apps/web/src/lib/db/schema.ts`.
- Migrations:
  - `apps/web/drizzle/0000_initial_schema.sql`
  - `apps/web/drizzle/0001_campaign_flow_config.sql`
- Seed generation:
  - `apps/web/scripts/write-seed-sql.ts`
  - output: `apps/web/db/seed.sql`

Main tables:

- `users`, `accounts`, `sessions`, `verification_tokens`
- `team_members`
- `brand_clients`
- `creator_profiles`
- `social_accounts`
- `campaigns`
- `campaign_assets`
- `campaign_applications`
- `campaign_matches`
- `comments`
- `activity_logs`

### APIs

Protected Admin APIs:

- `GET/POST /api/brand-clients`
- `PATCH /api/brand-clients/:id`
- `GET/POST /api/campaigns`
- `GET/PATCH/DELETE /api/campaigns/:id`
- `GET /api/creators`
- `GET/PATCH /api/creators/:id`
- `POST /api/creators/import/preview`
- `POST /api/creators/import/commit`
- `GET/POST /api/matches`
- `PATCH /api/matches/:id/status`
- `POST /api/matches/batch`
- `GET/POST /api/team-members`
- `PATCH /api/team-members/:id`
- `GET /api/activity-logs`

Public redacted staging API:

- `GET /api/staging/health`

The health endpoint returns only aggregate readiness signals and never returns secrets or business rows.

## 5. Production Flow Built So Far

### 5.1 Login Flow

1. User opens `/admin`.
2. If unauthenticated, server redirects to `/sign-in`.
3. User signs in with Google.
4. Auth callback checks allowlist and D1 access rows.
5. Approved admin/operator enters Admin workspace.
6. Unapproved users are sent to `/access-denied`.

### 5.2 Brand Client Flow

1. Admin opens `Brand Clients`.
2. Admin creates or edits a client.
3. Data is persisted to D1 `brand_clients`.
4. Action is recorded in `activity_logs`.
5. Campaign creation can bind to the client.

### 5.3 Campaign Flow

1. Admin opens `New Campaign`.
2. Admin selects Brand Client.
3. Admin fills Campaign Info.
4. Admin fills Content and uploads local file metadata.
5. Admin chooses Targeting Mode and Budget Visibility.
6. Save draft creates/updates D1 campaign as `draft`.
7. Publish creates/updates D1 campaign as `active`.
8. Campaign Management immediately shows the record.

### 5.4 Creator Flow

1. Admin opens `Creator Pipeline`.
2. Admin imports CSV or edits an existing creator.
3. Creator profile data persists to D1 `creator_profiles`.
4. Social handle metrics are stored in `social_accounts` when imported.
5. Admin can batch match or batch reject selected creators.

CSV fields for V0:

```text
name, platform, handle, profile_url, country, language, category, followers, avg_views, engagement_rate, email, whatsapp, price_min, price_max, currency, tags, notes
```

### 5.5 Match Board Flow

1. Admin opens `Campaign Match Board`.
2. Admin selects Campaign.
3. Admin manually adds a creator or receives batch matched creators from Creator Pipeline.
4. Creator card starts in `Evaluating`.
5. Admin moves card forward with `Advance`.
6. Admin moves card backward with `Retract`.
7. Admin can reject/on-hold with `×`.
8. Rejected card can be restored to previous workflow stage.

Match statuses:

```text
evaluating
recommended
contacted
negotiating
client_confirmed
rejected
content_pending
collaborated
canceled
```

### 5.6 Team Member Flow

1. Admin opens `Team Members`.
2. Admin adds email, name, role, status.
3. Active admin/operator users can sign in through Google.
4. Disabled users remain in D1 for audit history.

### 5.7 Audit Flow

Major operations write `activity_logs`, including:

- campaign create/update/delete
- match create/status change/batch operation
- creator update/import
- brand client create/update
- team member create/update

Operations Home reads recent activity from D1.

## 6. Staging Operations Manual

### Required Worker Secrets

Configured in Cloudflare Worker secrets:

```text
AUTH_SECRET
AUTH_GOOGLE_ID
AUTH_GOOGLE_SECRET
AUTH_ADMIN_EMAILS
```

Optional:

```text
AUTH_OPERATOR_EMAILS
AUTH_CREATOR_EMAILS
```

Never commit secret values to git.

### Google OAuth Redirect URI

Staging must be configured in Google Cloud Console:

```text
https://airacle-collab-web.aitist-dev.workers.dev/api/auth/callback/google
```

Local development redirect:

```text
http://localhost:3000/api/auth/callback/google
```

### Migration

Apply remote D1 migrations:

```bash
npm run db:migrate:remote
```

### Seeding

Only seed remote D1 when intentionally resetting demo data:

```bash
npm run db:seed:remote
```

### Deploy

Recommended deployment sequence:

```bash
npm run test
npm run typecheck
npm run lint
npm run build
npm run build:worker
npm run deploy:worker
cf-deploy refresh
npm run staging:smoke
npm run e2e:staging
```

### Daily Trial Workflow

1. Run `npm run staging:smoke`.
2. Sign in at `/admin`.
3. Add or confirm Brand Clients.
4. Create or edit a Campaign and bind it to a Brand Client.
5. Import or edit Creators.
6. Batch match creators to a Campaign.
7. Move creators through Match Board.
8. Check Operations Home metrics and Recent Activity.

## 7. Acceptance Checklist

### Automated Acceptance

Run:

```bash
npm run staging:smoke
npm run e2e:staging
```

Expected:

- `PASS staging health uses remote D1 and OAuth config`
- `PASS admin page redirects anonymous users to sign-in`
- `PASS admin APIs reject anonymous users`

The default Playwright suite verifies browser-level anonymous staging behavior:

- Health endpoint reports remote D1 and OAuth readiness.
- `/admin` redirects to `/sign-in`.
- Google sign-in CTA is visible.
- Protected Admin APIs reject anonymous requests.

For authenticated Admin workspace E2E, create a local storage state after signing in with an approved Google account:

```bash
mkdir -p apps/web/.auth
npx --workspace apps/web playwright codegen \
  --save-storage=apps/web/.auth/admin.json \
  https://airacle-collab-web.aitist-dev.workers.dev/admin
STAGING_AUTH_STORAGE_STATE=apps/web/.auth/admin.json npm run e2e:staging
```

The storage file is ignored by git and must not be committed.

### Manual Login Acceptance

1. Open `https://airacle-collab-web.aitist-dev.workers.dev/admin`.
2. Confirm redirect to `/sign-in`.
3. Click `Continue with Google`.
4. Sign in with an approved Google account.
5. Confirm `/admin` loads the workspace.
6. Confirm unapproved Google accounts go to `/access-denied`.

### Admin Workflow Acceptance

Brand Clients:

1. Add a client.
2. Edit and save it.
3. Confirm row updates.

Campaign:

1. Create campaign.
2. Select Brand Client.
3. Save draft.
4. Publish.
5. Confirm Campaign Management shows correct client and status.

Creator:

1. Import CSV or edit existing creator.
2. Save price/status/contact/notes.
3. Confirm Creator Pipeline refreshes.

Match:

1. Select campaign.
2. Add creator.
3. Advance/retract status.
4. Reject and restore.

Audit:

1. Open Operations Home.
2. Confirm Recent Activity contains latest operations.
3. Confirm metrics are populated from D1.

## 8. Verification Commands Already Used

Current verified command set:

```bash
npm run test
npm run typecheck
npm run lint
npm run build
npm run build:worker
npm run staging:smoke
npm run e2e:staging
```

Latest known passing result:

```text
test: 21 files / 58 tests passed
typecheck: passed
lint: passed
build: passed
build:worker: passed
staging:smoke: 3 checks passed
e2e:staging: anonymous browser checks pass; authenticated checks run when STAGING_AUTH_STORAGE_STATE is provided
```

## 9. Troubleshooting

### Google Login Goes To Access Denied

Cause: Google email is not allowlisted.

Fix:

- Add email to `AUTH_ADMIN_EMAILS`, or
- Sign in as an existing admin and add the user in `Team Members`.

### `/api/staging/health` Returns 503

Likely causes:

- Missing D1 binding.
- Missing Worker secret.
- D1 unavailable.

Check:

```bash
npx wrangler secret list --config apps/web/wrangler.toml
npm run build:worker
```

Redeploy:

```bash
npm run deploy:worker
```

### Admin API Returns 401

Expected when anonymous. Sign in first.

### Admin API Returns 403

Signed in account lacks admin/operator role.

### Campaign Missing From Management

Check:

- Save/publish request succeeded.
- Filters are not hiding the campaign.
- Campaign status is `draft`, `active`, `closed`, `completed`, or `canceled`.
- `npm run staging:smoke` reports campaign count greater than zero.

## 10. Current Risks And Next Technical Work

Current V0 is suitable for staging trial, but these items remain future work:

- Keep authenticated Playwright E2E storage state local until a stable test Google account/session strategy exists.
- Add R2-backed file storage if campaign assets need real upload/download.
- Add richer Campaign detail page if operators need full record history in one view.
- Add creator-facing portal after Admin workflow is validated.
- Add notification integrations only after manual status workflow is stable.
- Add custom domain when staging is ready to present outside the dev worker URL.

## 11. Source Documents

This document consolidates:

- `docs/product-brief.md`
- `docs/product-requirements.md`
- `docs/engineering-setup.md`
- `docs/ui-direction.md`
- `docs/staging-v0-acceptance.md`
- `docs/staging-operations-manual.md`
- `docs/superpowers/plans/2026-06-12-v0-app-foundation.md`
- `docs/superpowers/plans/2026-06-13-d1-data-backbone.md`
