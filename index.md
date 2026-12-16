---
title: Changelog
---

# Changelog

All notable features, updates, fixes, security work, and infrastructure changes for
the awards and grants app are tracked here in reverse chronological order.

This log was reconstructed from the Git history through commit `841dbc3` on
2026-08-12. Merge-only commits are omitted when the underlying feature or fix
commit is listed separately.

## 2026-12-16

### Added

- Admins can insert images in new, existing and default email templates,
  choose their display width and alignment, and add alternative text.

### Fixed

- Email merge fields copy as plain text. Saving and rendering email templates
  removes unintended code formatting from merge fields while preserving
  emphasis and other formatting.

## 2026-12-15

### Added

- Submission author email templates can use `{{residencyProgramDirectorEmail}}`
  in CC or BCC. Review & Send shows each applicant and their copy recipients.
  Missing, ambiguous or invalid director addresses block the batch and identify
  the submissions to correct. Test emails go only to the test inbox.

## 2026-12-11

### Fixed

- Show distinct heading styles in guidance previews and on published guidelines
  pages. Label the editor's formatting dropdown **Text style** and show the
  selected format alongside the label.
- Preserve blank lines between paragraphs in guidance previews and on published
  guidelines pages.

## 2026-12-08

### Added

- Admins can define email merge tags for submission answers, review answers,
  and submission notes. Follow-up types can also use answers from the linked
  previous submission. The email template editor updates its list of unique
  tags as admins select submission types or change the Round 2 audience.
- The Field Name dropdown shows up to 75 characters of the page title, when
  available, followed by up to 150 characters of the submission or review heading.
- Email previews and messages display a divider between individual responses
  when a merge field contains multiple submission or review answers.
- Added a database migration for per-type mappings and a PostgreSQL import
  script for the four existing feedback tags on instance 4, submission type 57.

### Fixed

- The submission type editor now displays saved email tags that use numeric
  question IDs, including the three YIA review tags. Missing or ambiguous
  fields remain visible so admins can select the intended question.
- Review feedback in applicant emails now comes from the questions mapped on
  the submission type. Unmapped review tags render blank. The built-in
  `{{submissionNotes}}` tag still uses the saved submission note.
- Round 2 invitation emails now include first-round feedback mapped on the
  destination submission type, even before an applicant starts a full proposal.
- The merge field selector and email template editor exclude inactive questions,
  headings, and file uploads from both current and previous submission types.

## 2026-12-07

### Added

- Admins can copy a closed instance into a new draft from General Configuration.
  The copy includes submission types, guidance, acceptance types, active pages,
  fields, and email templates. Applications and reviews stay in the original instance.

## 2026-11-24

### Added

- Let admins target email templates by Round 2 invitation status for linked
  submission types. Review the selected group and email count before sending.
- Let applicant email templates merge submission notes and the three YIA
  initial-proposal review comment sections. Round 2 templates with feedback
  fields show a sample message in the send preview.

## 2026-11-20

### Added

- Invite eligible applicants to linked Round 2 submission types directly from
  Reports and see each invitation's status in the same row.
- Let admins include reviewer-visible submission notes as a plain-text column
  in Reports CSV exports for instances with submission notes enabled.

### Fixed

- Restore the current report, filters, sort order, visible columns, page, and
  scroll position when returning from a submission detail page.

## 2026-11-17

### Fixed

- Include the latest rich-text edits when saving review responses, including
  edits merged into the editor's undo history.
- Clarify that saving a completed review updates its dashboard status. When a
  save fails, link reviewers to any answers that need attention.

## 2026-11-12

### Added

- Use the current instance name as the browser title and support an optional
  HTTP(S) `favicon_url` for the browser icon, with the existing default title
  and favicon as fallbacks.
- Add the nullable `award_instances.favicon_url` column through
  `prisma/manual-sql/2026-11-12-instance-favicon-url.sql`. Apply this SQL before
  deploying; the database change has not been applied from this checkout.

### Fixed

- Save explicit No responses to the reviewer conflict-of-interest question and
  restore either saved selection when reopening a review, including reviews
  without other configured questions.
- Preserve the previous conflict answer when review validation fails, and keep
  conflict notifications working when a reviewer changes No to Yes.

## 2026-11-11

### Added

- Support adding individual Neon reviewers from Reviewer Import. The form uses
  Neon account IDs for Neon instances while preserving the existing
  MemberClicks workflow and identity-conflict checks.

## 2026-11-02

### Added

- Record each account's last successful MemberClicks or Neon sign-in and show it
  in Reviewer Completion using the instance's configured timezone. Accounts
  without a tracked sign-in display "No login recorded"; earlier login history
  is not backfilled and existing sessions update only after signing in again.
- Provide the nullable `award_authors.last_login_at` column through
  `prisma/manual-sql/2026-11-02-author-last-login.sql`, to be applied before
  deployment. Login tracking failures are logged without blocking sign-in, and
  profile refreshes preserve the recorded timestamp.

## 2026-10-31

### Added

- Add an authenticated, instance-scoped Member Intel activity change feed with bounded pages, exact idempotent acknowledgments, durable deletion/relationship capture, and feed epochs. Existing member activity summaries remain compatible.
- Prepare the additive database journal, receipt tables, runtime-role grants, and capture triggers in `docs/database/member-intel-activity-changes.sql`. The production migration has not been applied. Deploy this source feed before Member Intel's daily 2 AM Central changes-only consumer; see `docs/member-intel-activity-changes.md`.
- Cover authentication, input validation, instance/consumer isolation, acknowledgments, and migration-required responses in contract tests.

## 2026-10-29

### Fixed

- Generate reviewer packet text with fully embedded Noto Sans fonts so accented,
  typographic, Greek, and Cyrillic characters render reliably without font-subset
  corruption.

## 2026-10-23

### Added

- Administrators can draft, preview, and publish applicant guidance with rich-text
  guidelines, instructions, eligibility requirements, and optional PDFs up to
  20 MiB. Instance defaults support per-submission-type overrides and document
  inheritance, replacement, or removal, with editor and publication history.
- Publish independent reviewer guidance from Review Admin. Published applicant
  guidance appears before and during submissions; reviewer guidance appears on
  Assigned Reviews and Review Guidelines. Existing document links remain available
  until replaced, and submission-type duplication includes guidance configuration.
- Add the three guidance tables through `docs/database/guidance.sql`, which must
  be applied before deploying this feature. Existing submissions and legacy
  document records are preserved.

## 2026-10-16

### Added

- Administrators can duplicate a submission type from Add/Edit Submission Types.
  Copies include settings, fees, dates, applicant fields, pages and repeatable-page
  limits, submission questions, and review questions. Active child types are
  included, conditional question references point to the copied questions, and
  copy names are numbered automatically. Existing submissions, reviewer
  assignments, and invitations are excluded. No database migration is required.

## 2026-10-15

### Changed

- Send submission confirmations, payment receipts, conflict notifications, and
  admin test/audience emails directly through Amazon SES using the existing
  AWS user's credentials. Preserve instance-specific senders, CC/BCC, templates,
  and audience batching while removing the AWS-API mail relay dependency.
- Include a plain-text email alternative and require an SES message ID before
  reporting acceptance. Disable SDK retries and report uncertain outcomes after
  timeouts or network/server failures to avoid duplicate sends.

## 2026-10-12

### Fixed

- Reduced Railway log volume by removing per-request instance-resolution diagnostics and avoiding internal error details in `/instance` responses; concise logging remains for actual resolution failures.

## 2026-10-05

### Added

- Instances can enable reviewer-facing submission notes in General Configuration.
  Review Admin provides a searchable submission list, type filters, and a shared
  rich-text note editor with the last editing admin and update time. Assigned
  reviewers see notes above review questions, including in PDF review mode;
  disabling the feature preserves saved notes. Database setup is supplied as
  manual SQL, without a Prisma migration.
- The reviewer import page includes an Add Single Reviewer form with active
  expertise choices, a preview of account matches and exact field changes, and
  confirmation before importing. The form shares the CSV import's identity
  checks and preservation rules and offers Add Another or Done after success.
- Administrators can import MemberClicks reviewers from CSV through Configuration
  → Review Admin, with a downloadable template, validation preview, and optional
  reviewer expertise. Imports preserve existing roles, populated profile fields,
  and review types, and reject duplicate or conflicting identities.

### Fixed

- Submission Notes now shows only submitted submissions and removes the title
  column from its list while preserving title search.
- Submission Notes now limits its type dropdown, submission list, and counts
  to active submission types in the current instance.
- The reviewer import page's available submission types list now shows only
  active types and reports when no active types are available.
- Admin report tables and CSV exports follow each submission form's page and
  question order, keeping related fields together across all submission types.
  Existing saved reports use the corrected order automatically; review columns
  follow the configured review question order.

## 2026-10-01

### Fixed

- Raised the middleware request limit to 25 MB so uploads within the advertised
  20 MB file limit are not truncated at 10 MB and rejected with a save error.

## 2026-09-29

### Changed

- Assignment previews group reviewers by submission and show final reviewer
  workloads separately, with a note that reviewer order does not indicate a role.
- When eligible reviewers have equal workloads, the assignment algorithm favors
  less-repeated reviewer pairs within the new plan while preserving workload
  limits and organization conflict checks.

### Added

- Administrators can export assignment algorithm previews as CSV, with one row
  per submission showing proposed reviewer names and emails, reviewer counts,
  and unfilled slots. Submissions without proposed reviewers are included.

## 2026-09-22

### Changed

- Updated Next.js and its matching ESLint configuration to version 15.5.26.
- Replaced the starter README with project setup, instance configuration, and
  verification instructions.

## 2026-09-18

### Added

- Administrators can upload PNG, JPEG, and WebP images up to 5 MB into submission
  and review question subheadings, with alternative text, display width, and
  alignment controls. Images are optimized and stored per instance; image-only
  subheadings are preserved when saving and reopening questions.
- Administrators can set separate display labels and stored values for radio,
  checkbox, and dropdown options in submission and review questions. Review
  scoring uses the stored values, so numeric scores can have descriptive labels.
- Question editors preserve option labels and values when switching field types
  or reopening an existing question. Existing choices and answers remain compatible
  without a database migration.

## 2026-09-10

### Added

- Administrators can duplicate custom email templates directly from the email
  list and immediately edit the saved copy. Copies preserve message content,
  CC/BCC, audience, and recipient filters while resetting the last-sent date.

## 2026-09-03

### Added

- Grant the local Admin role during MemberClicks login when the issued OAuth
  token contains the exact `ROLE_ADMIN` authority, while preserving existing
  roles and preventing duplicate Admin entries.

## 2026-08-25

### Changed

- Updated Next.js and its matching ESLint configuration to version 15.5.24.

## 2026-08-21

### Added

- Added per-instance administrator branding with managed logo, favicon, and
  login-artwork uploads; light and dark palette previews; semantic runtime
  theming; contrast guidance; and dynamic browser favicons.
- Added administrator-managed General Configuration for public instance details,
  login-page rich text, email sender identity, default guidelines, and time zone.

### Fixed

- Restored larger, centered client logos on the public landing page and dashboard
  sidebar, with matching placement in the administrator branding preview.

## 2026-08-20

### Added

- Send a separate styled payment receipt after a successful paid submission,
  including the amount, payment date, transaction reference, submission ID,
  submission type, and title.

## 2026-08-19

### Added

- Notify the configured instance contact when a reviewer first declares a
  conflict of interest, including submission and reviewer details while
  preserving the recorded conflict if notification delivery fails.

### Fixed

- Display heading-only review fields without question numbers while keeping
  answerable review questions consecutively numbered.

## 2026-08-12

### Added

- Added admin controls for duplicating submission questions and review questions,
  including reusable duplication logic and unit coverage for the server actions
  and helper behavior. (`841dbc3`)

## 2026-08-10

### Added

- Added a Neon SSO test flow with login start and callback routes, automatic
  Neon login handling, Neon author synchronization helpers, OAuth transaction
  utilities, and route/unit coverage for the integration. (`093a9ef`)

## 2026-07-29

### Security

- Updated Next.js to pick up the latest security patch available to the app at
  the time. (`c86db74`)

## 2026-07-27

### Changed

- Standardized user-facing and exported submission references around submission
  IDs instead of mutable submission titles across dashboards, reviews, reports,
  accepted decision imports, email flows, payments, and reviewer packets.
  (`bdd6529`)

## 2026-07-24

### Added

- Added user search to the user administration area, including reusable filtering
  utilities and unit coverage. (`89acd87`)

### Changed

- Updated user administration so coauthors are excluded from the main user admin
  list. (`89acd87`)

## 2026-07-08

### Changed

- Aligned the awards report management experience with the related abstracts
  management workflow, including report table actions and admin report behavior.
  (`149f3e8`)

## 2026-07-07

### Added

- Added test submission clearing from submission type administration, including
  the confirmation dialog and server action coverage. (`2768ad5`)

### Fixed

- Fixed admin dashboard submission chart behavior while adding test submission
  cleanup support. (`2768ad5`)

## 2026-07-01

### Added

- Added accepted-as import UI refinements and accepted-as type management
  improvements, with unit coverage for accepted-as actions. (`6a78bd4`)
- Added audience counts to email test sending so admins can see the size of the
  target audience before sending. (`8683202`)
- Added sample merge-field previews to email test sends so admins can validate
  personalized output before sending live audience emails. (`30d0a54`)

## 2026-06-30

### Added

- Added maximum-selection settings for checkbox questions in both submission and
  review forms, including admin configuration, respondent validation, reviewer
  validation, and unit coverage. (`2d6a72c`)
- Added accepted-as reference type administration, including create/edit
  workflows, report/export integration, and email template integration.
  (`40b18e5`)
- Added accepted decision import tooling for admins, including parsing,
  validation, admin UI, actions, and unit coverage. (`749382d`)

### Fixed

- Fixed exported email server helper behavior and covered the template helper
  path with tests. (`d121833`)

## 2026-06-23

### Changed

- Updated submission title copy in the dashboard and submission type picker to
  make the submission-start experience clearer. (`f59d2f5`)

## 2026-06-17

### Added

- Added minimum and maximum repeatable page submission limits, including admin
  page configuration, applicant-side enforcement, finalize-time validation, and
  readonly rendering support. (`45a7747`)

## 2026-06-16

### Security

- Hardened MemberClicks authentication and patched audit dependencies, including
  updated auth route handling, profile helper behavior, and unit tests.
  (`509eebc`)

### Fixed

- Bypassed the Next image optimizer for the home hero image to avoid production
  rendering problems. (`906ea80`)

## 2026-06-15

### Added

- Added per-question word count limits for rich text submission questions,
  including editor character counting, admin configuration, validation, and unit
  tests. (`55f3d87`)

### Security

- Secured auth cookies and tightened admin tenant checks across admin pages,
  dashboard routes, middleware, DAL helpers, redirects, submissions, review
  actions, reports, and payment flows. (`4aaf0db`)

### Fixed

- Handled legacy zero page group answers in readonly submission rendering.
  (`ee1318a`)

## 2026-06-12

### Added

- Added the first full draft of multi-submit pages, allowing repeatable page
  groups for submissions with applicant entry management, reporting support,
  review packet support, readonly rendering, S3 handling, and unit coverage.
  (`c0625b2`)

### Changed

- Applied schema updates needed for the evolving submission/page data model.
  (`1e64a13`)
- Removed the Coolify deployment workflow from the repository. (`53bbd84`)

### Fixed

- Fixed multi-submit page behavior around page group transactions, finalization,
  readonly displays, and editor interactions. (`52cdbb4`)

## 2026-06-11

### Added

- Added public submission links to report exports and committee-facing routes,
  with helper coverage for URL generation. (`79aca76`)

## 2026-06-10

### Changed

- Preferred abstract/submission titles in report submission displays where a
  human-readable title is still appropriate. (`6c05cd0`)
- Scoped submission answers to the applicant/author context to avoid mixing
  answers across authors or page groups. (`b6e87fe`)

### Fixed

- Fixed public client logo rendering on the landing page. (`6687c30`)
- Added sanitized database URL logging to the instance route to support safer
  operational debugging. (`64c25f3`)

## 2026-05-29

### Added

- Added service offline mode with middleware routing and coverage. (`c0fc270`)
- Expanded committee score output to include richer answer details and missing
  reviewer responses. (`dbc6e28`, `7e9a06b`)

## 2026-05-28

### Added

- Added committee score links for direct access to committee scoring views.
  (`eb3ddbd`)

## 2026-05-27

### Changed

- Allowed submissions to be finalized when remaining unanswered pages contain
  only optional questions. (`45e4196`)

### Fixed

- Added optional-page badges so unanswered optional-only pages are represented
  accurately in the submission workflow. (`5851710`)

## 2026-05-20

### Changed

- Updated outbound mail integration to use `ccEmail` and `bccEmail` payload
  fields for CC/BCC delivery. (`045792a`)

## 2026-05-19

### Added

- Added member-specific payment settings for submission types so payment rules
  can vary by member context. (`17330f5`)
- Allowed admins to preview invite-only rounds without requiring an active user
  invite. (`17b03e3`)

### Changed

- Removed the `n=` query parameter from report export URLs. (`1457290`)

## 2026-05-15

### Changed

- Updated report export links to derive their origin from the browser context.
  (`6c1a054`)

## 2026-05-14

### Added

- Added a reviewer completion admin table for tracking reviewer progress.
  (`b0e1292`)

### Changed

- Updated reviewer admin ordering and report export behavior. (`db4aa01`)
- Aligned the payment transaction schema with the database. (`96d47b0`)
- Refined payment return and redirect origin handling to use browser and public
  origins consistently. (`f3647cb`, `b7c313f`, `571d4e5`)

## 2026-05-13

### Added

- Added a static Collect Checkout payment flow for paid submissions. (`dd148aa`)

### Fixed

- Fixed payment context server action exports. (`717c486`)
- Avoided false canceled-payment banners after successful or neutral payment
  returns. (`915788a`)
- Fixed host/origin resolution when returning from payment. (`9533ca5`,
  `a48094b`)

## 2026-05-11

### Added

- Added rich text support to email templates. (`fc1a48c`)
- Added CC and BCC support for audience emails. (`2e84f17`)

## 2026-05-08

### Added

- Added assignment algorithm preview tooling for admins, including submission
  type scoping and a publish action for applying generated assignments.
  (`5340654`, `85c1816`, `d52a0a9`)
- Added an optional review conflict question to support reviewer conflict
  disclosures. (`0916f25`)

## 2026-05-06

### Added

- Added reviewer filtering by submission type and reviewer assignment visibility
  by submission type in the reviewer administration workflow. (`baa0278`,
  `d923bcf`)

## 2026-05-05

### Changed

- Removed submitted timestamps from confirmation emails. (`081d80c`)

## 2026-04-27

### Added

- Added dynamic reviewer guidelines. (`b5b53e5`)
- Added reviewer assignment counts for admin assignment visibility. (`0273fd1`)

## 2026-04-24

### Added

- Added reviewer counts to the report builder. (`21c579e`)
- Added Coolify auto-deploy configuration. (`d9a684f`)

### Changed

- Cleaned report builder review output and refined score averages. (`8ca90af`,
  `1b9e7d4`)

## 2026-04-23

### Changed

- Simplified and refined review packet PDF content and layout, trimmed extra PDF
  text, and renamed the review packet button for clearer reviewer use.
  (`8ace8b2`, `480c63a`, `eb4905e`, `fff41c9`)

## 2026-04-22

### Added

- Added review-side submission question filtering so review packets and review
  pages can hide or show submission answers based on configured review needs.
  (`620de0f`)
- Added submission type filtering to reviewer assignments. (`776904c`)

## 2026-04-21

### Added

- Added PDF-only review-side submission exports for reviewer packets. (`7f3f0ef`)
- Added a review form scroll shortcut for faster reviewer navigation.
  (`9fc9848`)

## 2026-04-19

### Fixed

- Filtered readonly submission branches so conditional or branched answers render
  correctly in admin, reviewer, and applicant views. (`3229688`)

## 2026-04-17

### Changed

- Normalized line endings in the MemberClicks authentication helper. (`b9c8917`)

## 2026-04-16

### Added

- Added per-instance email sender configuration for outgoing mail. (`ec7c7d4`)

### Changed

- Increased the server action upload size limit for larger submission payloads or
  files. (`7db8ecb`)

## 2026-04-13

### Added

- Added tracking for CollectCheckout submission transactions in the database and
  finalization flow. (`cd7735c`)

### Changed

- Updated instance lookups so only active instances are eligible for public
  instance resolution. (`e077cc7`)

## 2026-04-09

### Added

- Added rich text subheadings to review questions. (`b6e325f`)
- Added heading-only review questions for non-scored/instructional review form
  sections. (`f4bd9e0`)

## 2026-04-06

### Added

- Added the initial internal API route for member intelligence activity.
  (`2a5ffc0`)

## 2026-04-02

### Added

- Added rich text support to submission question subheadings across admin
  configuration, applicant forms, review pages, reports, readonly submission
  sections, and finalize handling. (`3a8db10`)

### Fixed

- Fixed bullet list rendering in rich text subheadings. (`8af8cf7`)

## 2026-04-01

### Added

- Added an email field type flag option for submission questions, including admin
  setup, applicant validation, rendering, and unit coverage. (`d89fb4b`)

## 2026-03-31

### Added

- Added paid submission functionality with submission type payment settings,
  finalize-time payment handling, success/cancel routes, and payment button UI.
  (`2c70e27`)

### Changed

- Moved the coauthor management box below the submission steps. (`7c5f633`)

### Fixed

- Removed a duplicate ending from confirmation emails. (`957486f`)

## 2026-03-27

### Added

- Added dynamic sidebar guideline links for submissions, including navigation
  helper coverage. (`05ff091`)

## 2026-03-26

### Fixed

- Hid invited submissions when the user no longer has active invites. (`15026d3`)

## 2026-03-24

### Added

- Added configurable coauthor fields per submission type, including admin
  toggles, applicant coauthor management, label helpers, and unit coverage.
  (`9b4869b`)

### Changed

- Removed legacy award author role usage from admin, email, user administration,
  coauthor, and shared type code. (`e0bc0cb`)

## 2026-03-23

### Added

- Added the first draft of the coauthor system, including submission type
  controls, applicant coauthor actions, manager UI, and tests. (`be7642f`)

## 2026-03-20

### Changed

- Tested instance resolution by submission URL host, then reverted the approach
  to restore the prior instance route and landing-page behavior. (`f72310b`,
  `616686d`)

## 2026-03-17

### Changed

- Updated round two labels in submission type dialogs. (`a39fce7`)
- Simplified submission type audience labels in admin tables. (`42b8c1b`)

## 2026-03-16

### Changed

- Updated login and logout flows to use `sso_domain`, including related
  MemberClicks login parameters and instance schema fields. (`0f243f5`,
  `1426297`)

## 2026-03-13

### Added

- Added round two workflows on both admin and user sides, including round
  invites, invite controls, invited submission cards, review visibility,
  submission finalization changes, and review assignment support. (`c8b2acb`)
- Added submission type audience gating so submission types can be limited to
  members or opened to all eligible users. (`e0fce46`)

## 2026-03-12

### Added

- Added unit coverage for report helpers, cookie utilities, editor URLs, email
  templates, field type helpers, S3 helpers, and report metadata. (`5e3441a`)

### Changed

- Removed unassigned submission types from reports. (`cb01cb1`)
- Redirected logout to the app landing page. (`894ed9d`)

## 2026-03-09

### Added

- Added user administration with instance role editing. (`2275106`)
- Added a volunteer role that bypasses submission windows where appropriate.
  (`ae6f052`)
- Added an external Create Account button on the landing page. (`4ddaa3d`)

### Fixed

- Fixed submission question reorder cache revalidation. (`909c155`)
- Fixed drag-and-drop reorder state persistence for submission and review
  questions. (`c22fcb0`)

## 2026-03-07

### Changed

- Allowed admins to test submission forms outside open submission windows using
  the real admin test forms. (`dafaf24`)
- Removed legacy preview routes in favor of the real admin test flow.
  (`5eb7037`)
- Updated login button labels to say "Log In". (`1fb08b7`)

## 2026-03-05

### Added

- Added timezone-aware submission windows with exact open and close times,
  submission type admin controls, dashboard visibility handling, and unit
  coverage. (`532ee2e`)
- Added review open/close scheduling and enforcement in review pages, review
  actions, and admin review question management. (`0498616`)

## 2026-03-04

### Added

- Added guideline URLs to submission types and moved guideline links onto
  submission type cards. (`c831dbd`, `1e01fc7`)

### Changed

- Updated submission type guideline links to use CloudFront URLs. (`8a07b11`)

## 2026-03-03

### Added

- Added guideline file handling and CloudFront URL support in dashboard cookie
  utilities, guidelines pages, and layout. (`f9dfe71`, `5c66604`)

### Changed

- Updated submission open/close handling. (`bbea9c8`)
- Restricted upload fields to DOCX and PDF files. (`5c0d037`)

## 2026-03-02

### Added

- Populated landing page text from the database instance record and included
  `login_page_text` in the instance cookie. (`2f06b92`, `028c601`)

### Changed

- Updated page metadata, display polish, landing page text width, and initial
  submission listing order. (`52dda35`, `5521236`, `35e756c`, `d85a96f`)

## 2026-02-26

### Changed

- Updated the step/page submission flow. (`b306b57`)
- Moved the United States to the top of country dropdowns. (`e51b703`)

## 2026-02-24

### Added

- Added initial unit tests for the then-current behavior. (`4632238`)

### Fixed

- Applied bug fixes after the February field and rendering changes. (`8a192db`)

## 2026-02-23

### Added

- Added a heading field type option for non-answer/instructional submission
  fields. (`e281642`)

### Changed

- Tweaked question rendering information. (`3a2e11a`)

### Fixed

- Fixed a bug where a step showed as complete when no questions on the step were
  required. (`beb7f59`)

## 2026-02-20

### Added

- Added "Other" field support for selectable answers. (`291a21a`)
- Added country and state dropdown field support, then updated options to show
  full names instead of abbreviations. (`dfa419e`, `6c48de2`)
- Added admin-controlled question show/hide logic. (`dc3c569`)

### Changed

- Removed visible ordinals from questions to keep show/hide behavior consistent.
  (`fb32377`)

## 2026-02-13

### Fixed

- Fixed linting errors across the app. (`dba3a9c`)

## 2025-12-05

### Changed

- Updated the Next.js version used by the app. (`41560ce`)

## 2025-11-10

### Changed

- Cleaned up Prisma generation and schema configuration by removing the shadow
  database setting, moving generated client output out of the local directory,
  updating Prisma client generation options, and downgrading the Prisma client
  for compatibility. (`96db492`, `263dfc8`, `18c468e`, `1d1e605`)

## 2025-11-08

### Added

- Added the rich text editor to submission and review form experiences.
  (`4aa7ea7`)

## 2025-11-04

### Added

- Added reusable rich text editor components. (`8b712f2`)

## 2025-10-27

### Added

- Completed admin dashboard chart work after adding additional charts.
  (`bea8345`, `3a8d0ad`)

### Fixed

- Resolved TypeScript errors from the chart/admin dashboard work. (`acade96`)

## 2025-10-26

### Added

- Added shadcn chart support, reorganized admin navigation, and introduced the
  initial dashboard charts. (`572c96f`, `d2fad14`)
- Added working default email template support. (`cc92acc`)

## 2025-10-25

### Added

- Completed test email and regular audience email sending. (`3f07543`)

## 2025-10-24

### Added

- Added the initial email administration section. (`b137502`)
- Added the email creation form. (`60ef973`)
- Hooked up test email sending. (`b6cb4fb`)

### Changed

- Added sidebar hover states and visual pills to admin navigation. (`9d95dae`)

## 2025-10-22

### Added

- Added numerical scoring and average calculations to reporting. (`6878be7`)

## 2025-10-21

### Changed

- Reworked the initial reports area into a report builder. (`2d0e16e`)
- Removed breadcrumbs from the navigation experience. (`92de705`)

## 2025-10-20

### Added

- Added the initial reports section, report data table buildout, and report table
  actions for view, edit, and unsubmit. (`827e92e`, `bb54d0f`, `47e199d`)

### Changed

- Clarified navigation options. (`7f139c9`)

## 2025-10-17

### Changed

- Moved reviews out of a collapsible dashboard area and into a dedicated page.
  (`6a22ebc`)

## 2025-10-16

### Added

- Added custom review questions, reviewer assignment, rendered review questions,
  and the completed review submission flow. (`58d2698`, `f89a0e1`)

## 2025-10-15

### Added

- Added a review guidelines page. (`1345fcf`)

### Changed

- Applied minor text updates across the system. (`1345fcf`)

## 2025-10-10

### Added

- Added submission naming. (`a48422d`)

### Changed

- Gated review navigation/options by user roles. (`c350ca7`)
- Updated base64 encoding in the logout route. (`57f0d01`)

### Fixed

- Fixed a build error after early app integration work. (`5ded2f7`)

## 2025-10-09

### Added

- Added instance-specific styling. (`21c2e8f`)
- Added file upload questions backed by S3 storage. (`3ed9333`)
- Added final submission confirmation emails using SES. (`d9a9cfa`)

### Fixed

- Fixed logout issues and refined the logout flow. (`6529acc`, `fe5ef04`)

### Removed

- Deleted the legacy Award PRD file from the repository. (`bcd808c`)

## 2025-10-08

### Added

- Added edit, final submit, and submitted-view behavior for submissions.
  (`a2b1512`)

## 2025-10-07

### Added

- Added initial dynamic question rendering for paragraph and single-line fields.
  (`84d7364`)
- Added checkbox, radio, and dropdown rendering for submission questions.
  (`421af01`)
- Completed the initial homepage design. (`f6d28da`)

## 2025-10-06

### Added

- Added admin breadcrumb navigation. (`5f2368e`)

## 2025-10-03

### Added

- Added dynamic submission type pages and question stubs after selecting a
  submission type. (`12bd76d`)
- Added immediate creation of new submissions in the award table to support
  future editing and display submissions in the applicant list. (`0f37180`)
- Added instance-specific logo display. (`7df87af`)

### Changed

- Updated custom logo rendering to use Next Image and allow CloudFront-hosted
  images in configuration. (`585a79f`)

## 2025-10-02

### Changed

- Reimagined administration around a submission type to pages to questions
  hierarchy, replacing the earlier award-type/award-question organization.
  (`568b9d3`)

## 2025-09-18

### Added

- Added award types and award questions administration sections. (`97f12f7`)

## 2025-09-12

### Added

- Added the dashboard sidebar, admin DAL, and the first sidebar option model.
  (`57c6fcd`)

## 2025-06-23

### Added

- Implemented the MemberClicks login flow. (`bd99f72`)

## 2025-06-20

### Added

- Added the initial local Next.js, Prisma, and development environment setup.
  (`6b9e6d2`)

### Changed

- Merged remote repository content into the local setup and removed obsolete
  architecture/task files. (`293d56d`, `a3420c4`)

## 2025-06-18

### Added

- Created the initial repository. (`28f366c`)
