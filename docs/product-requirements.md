# Collab Product Requirements Document

Version: v1.0  
Date: 2026-06-12  
Status: V0 product baseline approved for implementation  
Repository: `airacle-ai/Collab`  
Milestone: `V0 Operating Workflow`

## 1. Repository Context

`airacle-ai/Collab` is the official development repository for Airacle Collab. Older planning work remains in `airacle-ai/collab-airacle`; new production code, issues, staging setup, and implementation decisions should live here.

Current repository status:

- Private repository created on 2026-06-11.
- Default branch: `main`.
- Initial commit includes README, product brief, engineering setup, UI direction, AGENTS.md, and gitignore.
- Milestone created: `V0 Operating Workflow`.
- V0 starter issues cover stack decision, scaffold, schema, admin dashboard, CRUD, matching workflow, creator portal, and staging deployment.

This PRD aligns the planning material with the official development repository and should be treated as the V0 product source of truth unless superseded by later reviewed product docs.

## 2. Product Summary

Collab is Airacle's creator collaboration operating platform for overseas social media marketing. V0 starts as an internal operating system for Airacle, not a complete public SaaS marketplace.

The product helps Airacle manage:

- Advertiser or brand campaign requirements.
- Creator/KOL/KOC profiles and social account data.
- Creator applications and cooperation interest.
- Manual campaign-to-creator matching.
- Status tracking from evaluation through collaboration.

The first goal is to ship a practical web product Airacle can use in real operations before expanding into advertiser self-serve, AI automation, payments, contracts, or more advanced SaaS workflows.

V0 should be understood as an Admin-driven creator CRM + campaign matching + pipeline status management product. It should not be designed as an open marketplace in the first release.

## 3. V0 Product Goals

1. Airacle Admin can enter brand campaign requirements as structured Campaign records.
2. Admin can create, search, filter, and maintain Creator profiles and social account data.
3. Admin can invite Creators, and invited Creators can sign in, maintain lightweight profiles, browse active campaigns, and apply or express interest.
4. Admin can review applications, manually match creators to campaigns, record recommendation reasons, and update match status.
5. The product stores reusable Creator, Campaign, Application, and Match history for future workflow improvement.
6. The staging product gives the team a concrete surface for reviewing fields, workflows, UI, and V1 scope.

## 4. V0 Non-Goals

V0 intentionally does not include:

- Advertiser self-serve onboarding or advertiser login.
- Payments, withdrawals, or revenue sharing.
- Contracts or e-signature.
- In-app chat or complex negotiation.
- Social media OAuth data ingestion.
- AI review, AI matching, or automated approval.
- Wallet or payout ledger.
- Mobile app.
- Complex admin permission model.
- Open creator self-registration.
- Crawlers, automatic creator sync, or social account scraping.
- Automatic email, WhatsApp, or Telegram notifications.

Manual data entry is acceptable in V0 if it helps Airacle validate the workflow quickly.

## 5. Users

### Airacle Admin

Internal core user. Admin creates campaigns, manages creators, reviews applications, manually matches creators to campaigns, and tracks collaboration status.

Primary needs:

- See active work and pending queues clearly.
- Maintain a searchable creator database.
- Convert advertiser requirements into campaign records.
- Compare creator applications and manually selected candidates.
- Track status, notes, expected price, negotiated price, confirmed price, recommendation reason, and client feedback.

### Creator

External lightweight user. Creator is invited by Admin, maintains profile information, browses open campaigns, and submits cooperation interest or applications.

Primary needs:

- Keep profile and social account data up to date.
- Browse campaigns that are open for applications.
- Understand campaign brief, target platforms, region, content type, collaboration type, and timeline.
- Apply quickly and track application history.

### Advertiser

V0 does not require advertiser login. Airacle sales or operations collects advertiser requirements and enters them into the system.

Primary needs:

- Give Airacle campaign requirements without learning a new tool.
- Receive useful creator recommendations from Airacle.
- Confirm or reject recommended creators through Airacle-managed communication.

## 6. Authentication and Access

V0 should use Google OAuth through Auth.js. The teammate Google Auth design in `/workspace/ABC-work/docs/superpowers/specs/2026-06-12-google-auth-design.md` is accepted as the technical reference, with V0-specific product constraints below.

### 6.1 V0 Auth Rules

- Login method: Google OAuth only.
- No open public registration.
- No public role-selection onboarding in V0.
- Advertiser / Brand login is not available in V0.
- MCN role is not available in V0.
- Admin and operator accounts must be pre-approved by email allowlist, seeded records, or environment configuration.
- Creator accounts must be created or invited by Admin before the Creator can access the portal.
- A Google account email must match an approved Team Member, Creator invite record, or environment allowlist before access is granted.
- If a Google login email is unknown, show a clear "Access not enabled" screen and do not create an active product user.

### 6.2 First Login Flow

```text
User opens sign-in page
→ Clicks "Continue with Google"
→ Auth.js handles Google OAuth callback
→ System checks D1 or environment allowlist for matching TeamMember or Creator invite email
→ If matched, create or link User record
→ Assign role from the existing invite/allowlist record
→ Route admin/operator to Admin workspace
→ Route creator to Creator profile completion
→ If no match, deny access with a support/contact message
```

### 6.3 Returning Login Flow

```text
User opens protected page
→ Existing Auth.js session is checked
→ User role is loaded from D1
→ Admin/operator goes to Admin dashboard
→ Creator goes to Creator portal
```

### 6.4 User Roles

V0 roles:

- `admin`: can manage all V0 objects and team access.
- `operator`: can manage creators, campaigns, matches, comments, and activity logs.
- `creator`: can manage own profile and applications only.

Future roles:

- `advertiser`
- `mcn`

The future roles from the teammate design should not be exposed in V0.

## 7. Core Workflow

```text
Airacle collects advertiser brief
→ Admin creates campaign
→ Admin publishes campaign as active
→ Admin invites or activates selected creators
→ Creator browses campaign marketplace
→ Creator applies or expresses interest
→ Admin reviews applications
→ Admin adds or adjusts creator matches
→ Admin recommends selected creators to client
→ Client confirms or rejects through Airacle
→ Admin updates match status and notes
→ Collaboration history is retained
```

## 8. V0 Modules

### 8.1 Admin Dashboard

Purpose: daily operating overview.

Required content:

- Active campaigns.
- Creator database size.
- Pending applications.
- Matches needing follow-up.
- Recently updated campaigns.
- Quick actions for creating creators and campaigns.

### 8.2 Creator Database

Required capabilities:

- Creator list.
- Creator detail.
- Create and edit creator records.
- Bulk import creators from CSV.
- Invite creators to complete their profiles.
- Search and filters.
- Internal notes and status.

Minimum fields:

- Name or display name.
- Country or region.
- Languages.
- Platforms: TikTok, Instagram, YouTube.
- Profile links.
- Follower count.
- Average views or engagement data.
- Content categories and tags.
- Contact details.
- Rate range.
- Notes.
- Status: to contact, contacted, available, not suitable, blacklist.

CSV import fields:

```text
name, platform, handle, profile_url, country, language, category, followers, avg_views, engagement_rate, email, whatsapp, price_min, price_max, currency, tags, notes
```

CSV import behavior:

- Admin uploads a CSV file.
- System validates required columns and shows a preview before import.
- System should report row-level errors for missing required fields or invalid numeric values.
- Duplicate detection should use `platform + handle` or `profile_url`.
- Import should create Creator profiles and SocialAccount records.
- V0 does not need crawler enrichment, automatic social sync, or external API lookup.
- Tags can be comma-separated text in V0.

### 8.3 Campaign Management

Required capabilities:

- Campaign list.
- Campaign detail.
- Create and edit campaign requirements.
- Publish active campaigns to the Creator portal.
- Close or complete campaigns.
- Save draft and continue through a step-based campaign creation flow.
- Show creator-facing preview only inside campaign creation or campaign detail contexts.

Minimum fields:

- Campaign name.
- Brand or client name.
- Product name.
- Product link.
- Target countries or regions.
- Target platforms.
- Budget range.
- Budget visibility setting.
- Collaboration type: paid, gifted, affiliate, or mixed.
- Content type: short video, post, review, unboxing, livestream.
- Creator quantity needed.
- Brief and requirements.
- Deadline.
- Notes.
- Status: draft, active, completed, closed.
- Created and updated timestamps.

V0 campaign creation flow:

1. Campaign Info: campaign name, brand/client, target region, target language, campaign objective.
2. Content Requirements: platform, deliverable format, content brief, required talking points, prohibited content.
3. Creator Requirements: target market, creator category, creator quantity, platform metrics expectations.
4. Budget and Visibility: internal budget range, optional creator-facing rate range, collaboration type, deadline.
5. Review: creator-facing preview, validation/completeness hints, save draft, publish active campaign.

The Back / Save draft / Continue / Publish bottom action bar belongs to this campaign creation flow only. It must not appear on Dashboard, Creator Pipeline, Match Board, Reports, Settings, or Creator Portal pages.

Creator-facing budget visibility:

- V0 should not show the internal total campaign budget to Creators by default.
- Creator-facing campaign detail may show collaboration type, requirements, timeline, and optional price range.
- Admin can decide whether to show a price range on a campaign.
- Internal budget and client budget remain Admin-only.

### 8.4 Application and Match Workflow

The match record is the key V0 operating object.

Required capabilities:

- Creator can apply to an active campaign.
- Admin can manually add a creator to a campaign.
- Admin can view applications and matched creators inside Campaign detail.
- Admin can update match status, expected price, negotiated price, confirmed price, recommendation reason, and internal notes.
- Admin can distinguish creator-submitted applications from admin-added matches.

Minimum fields:

- Campaign.
- Creator.
- Source: creator application or admin added.
- Recommendation reason.
- Expected price from Creator, optional.
- Negotiated price from Admin/BD, optional.
- Confirmed price, required only when the match is confirmed.
- Currency.
- Status enum: `evaluating`, `recommended`, `contacted`, `negotiating`, `client_confirmed`, `rejected`, `content_pending`, `collaborated`, `canceled`.
- Internal notes.

Status flow:

```text
`evaluating`
→ `recommended`
→ `contacted`
→ `negotiating`
→ `client_confirmed` / `rejected`
→ `content_pending`
→ `collaborated` / `canceled`
```

V0 can initially expose a simplified operating path in the UI, but the data model should allow the full status set above.

### 8.5 Creator Portal

Required screens:

- Creator profile completion from invitation.
- Campaign marketplace.
- Campaign detail.
- Application submission.
- Creator application history.

V0 Creator Campaign Marketplace behavior:

- The marketplace must be backed by active Campaign records, not hard-coded presentation cards.
- Creator-facing campaign cards should hide internal total budget, internal notes, client feedback, and operator-only status.
- Cards should show campaign name, collaboration type, content type, platform, target region/language, timeline/deadline when available, and optional creator-facing rate range.
- Draft or internal campaigns should not be shown to Creators unless explicitly rendered as an Admin preview.

Creator application fields:

- Selected social account or platform.
- Expected price, optional.
- Expected publish timing.
- Short pitch or cooperation note.
- Relevant case links, optional.
- Additional notes, optional.

## 9. Information Architecture

```text
Admin
├── Dashboard
├── Creators
│   ├── Creator List
│   └── Creator Detail
├── Campaigns
│   ├── Campaign List
│   └── Campaign Detail
│       ├── Brief
│       ├── Applications
│       ├── Matched Creators
│       └── Internal Notes
└── Matches / Follow-up Queue

Creator Portal
├── Invite Acceptance / Sign In
├── Profile
├── Campaign Marketplace
├── Campaign Detail
├── Apply / Express Interest
└── Applications
```

## 10. Data Objects

V0 schema should use typed models and explicit status enums.

Recommended objects:

- `User`
- `Account`
- `Session`
- `CreatorProfile`
- `SocialAccount`
- `Campaign`
- `CampaignApplication`
- `CampaignMatch`
- `BrandClient`
- `TeamMember`
- `Comment`
- `AuditLog` or lightweight status history, if feasible in V0

V0 should keep room for future advertiser, AI review, wallet, and reporting objects, but those features should not be exposed until later versions.

Auth.js-managed account/session tables should be backed by D1. Product roles should come from the app `User` / `TeamMember` / Creator invite records, not from a public role picker.
This remains future architecture guidance rather than a current V0 acceptance requirement.

## 11. Permissions

- Unauthenticated users can only access sign-in or invite acceptance surfaces.
- Creator accounts are Admin-created or invited in V0; open self-registration is not available.
- Unknown Google accounts cannot access any workspace.
- Creator can only manage their own profile, social accounts, and applications.
- Creator can only see active campaigns.
- Creator cannot see internal notes, client feedback, or other creators' private application details.
- Admin can manage all creators, campaigns, applications, and matches.
- Admin-only actions must be validated server-side.
- Team members can be represented with simple roles in V0: admin and operator.

## 12. UI/UX Requirements

Collab should feel like a clear campaign operations product, not a decorative marketing dashboard. The main UI framework should reference the TikTok Ads Manager screenshots provided by the team: black global top navigation, light workspace, left workflow stepper, central form panels, optional right preview, and a bottom action bar for Back / Continue / Publish.

Product language:

- V0 interface language is English.
- Avoid mixed Chinese/English UI labels in product screens.
- Chinese notes can remain in internal planning docs or design discussion, but production UI text should be English unless a localized language mode is explicitly added later.
- Navigation, buttons, table headers, empty states, form labels, validation messages, and status actions must use English.

Design principles:

- Calm, professional, and workflow-forward.
- Suitable for repeated daily use.
- Clear navigation, form panels, filters, detail panels, and status changes.
- Dense but readable dashboards.
- Campaign detail should be a practical work surface for brief, applications, matched creators, status, and notes.
- Creator portal should be lightweight and credible, with short paths to profile completion and application submission.
- Pages must not present fake, disconnected workflow surfaces. If a page is not fully implemented, it should either use real API-backed data, show a clear empty state, or be marked as unavailable for V0.
- Global layout actions must be context-aware. Campaign creation controls belong to campaign creation only; they should not appear on unrelated operating pages.

Campaign creation should follow a step-by-step structure:

1. Campaign Info: campaign name, brand/client, product, objective.
2. Content Requirements: platforms, deliverables, brief, must include, prohibited content.
3. Creator Requirements: target market, language, creator quantity, creator category, follower range.
4. Target & Budget: countries, budget/rate range, deadline, schedule.
5. Review & Publish: summary, completeness hints, save draft, publish.

Visual direction:

- Top bar should use a near-black background.
- Workspace should use a light gray background with white content panels.
- Brand blue should be the primary accent for active navigation, selected cards, radio states, and primary buttons. Use the lighter blue portion of the Airacle icon reference as the color direction.
- Selection cards should use a brand blue outline and filled radio indicator.
- Avoid using the Stakent dark dashboard style as the main V0 framework. It can remain a secondary visual exploration for internal metrics only.

UI review status:

The UI direction now references the TikTok Ads Manager style screenshots shared on 2026-06-12. Final UI review is still not complete. This PRD defines product structure, core fields, and workflow requirements, but page layout, component states, field order, filters, empty states, responsive behavior, and detailed interactions must be synchronized after the UI files are updated and approved.

Engineering should not treat the current UI direction as a frozen visual delivery standard.

## 13. Acceptance Criteria

V0 is acceptable when Airacle can:

1. Admin signs in with Google and sees an operating dashboard.
2. Admin creates creator profiles manually.
3. Admin bulk imports creators from CSV using the agreed CSV columns.
4. Admin creates a brand campaign, saves it as draft, publishes it, and sees it in Campaign Management.
5. Admin controls whether a Creator-facing campaign shows a price range.
6. Admin can batch match or reject creators from Creator Pipeline.
7. Admin can move creator cards through Match Board stages, reject them, and restore them.
8. Admin can view, duplicate, close/archive, and delete eligible campaigns in Campaign Management.
9. Admin manually adds creators to a campaign when needed.
10. Admin updates match status through `evaluating`, `recommended`, `contacted`, `negotiating`, `client_confirmed` / `rejected`, `content_pending`, `collaborated`, or `canceled`.
11. Admin records expected price, negotiated price, confirmed price, recommendation reason, and internal notes.
12. Campaign and match updates persist after refresh through D1.
13. The team can use staging to review fields, workflow, and next product scope.
14. Unknown Google accounts are denied access.
15. Invited Creator signs in with matching Google email and lands on profile completion.

## 14. Staging Seed Data

Staging should include realistic sample data so the UI can be evaluated as an operating product rather than an empty shell:

- 5 Campaigns.
- 30 Creators.
- 20 Match/Application records.
- 3 Brand/Client records.
- 5 Team Members.
- 10 comments or activity log entries.

Seed data should cover multiple platforms, countries, statuses, and collaboration types.

## 15. Notifications

V0 should not send automatic email, WhatsApp, or Telegram notifications.

Required V0 behavior:

- Store status changes in-app.
- Show current status to Admin and Creator where appropriate.
- Record comments or activity logs for internal traceability.

Future notification channels can be added in V1/V2 after the workflow is validated.

## 16. V0 Starter Issue Alignment

The existing starter issues map to this PRD, with two important updates:

- `#3 Define Creator, Campaign, Application, and Match data models` should include Auth.js D1 tables, CSV import fields, invite-based Creator records, price fields, match statuses, BrandClient, TeamMember, Comment/ActivityLog.
- `#5 Build Creator and Campaign CRUD flows` should include simple CSV import for Creators.

- `#1 Decide V0 stack and repository structure`
- `#2 Scaffold web app foundation`
- `#3 Define Creator, Campaign, Application, and Match data models`
- `#4 Build Admin dashboard and operating queues`
- `#5 Build Creator and Campaign CRUD flows`
- `#6 Build Campaign detail matching workflow`
- `#7 Build Creator portal basics`
- `#8 Prepare staging deployment`

Recommended execution order remains issue order, with schema and status enums settled before UI CRUD work expands.

## 17. Later Versions

### V1

- Advertiser login and self-serve campaign creation.
- Open creator self-registration.
- More complete campaign review workflow.
- Notification emails.
- Better reporting and operational analytics.

### V2

- AI campaign review.
- AI-assisted creator recommendations.
- Wallet or payout ledger.
- Social media data ingestion.
- AI UGC script or creative support.
- Email, WhatsApp, or Telegram notifications.

### V3

- Payments and withdrawals.
- Contracts.
- In-app communication.
- Multi-tenant agency workflows.
