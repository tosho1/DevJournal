# Roadmap

Use only the approved native PHP, lightweight MVC, HTML5, CSS3, vanilla JavaScript, MySQL/PDO, PHP sessions, and Composer stack. Every phase has acceptance criteria and verification requirements. Preserve practice DB `portfolio_blog`; do not create databases or change data without separate authorization.

## Phase 0 — Decisions and safety

Resolve Home content, category URL/order, pagination, slug-change behavior, deletion semantics, upload formats/limits, author/profile, CLI operator/password policy, rate-limit thresholds, timezone display, exact versions/hosting/secrets/backup, Markdown parser/sanitizer, DB grants/migration operator, test framework.

**Acceptance:** decisions are documented; `portfolio_blog` is excluded; local/prod names are `devjournal_dev`/`devjournal_prod`; no assumptions are presented as approvals.

**Verification:** cross-document scope/security/database consistency review and threat/data-flow review.

## Phase 1 — Foundation and data boundary

Create minimal Composer/MVC routing and configuration, PDO boundary, error handling, UTC handling, and assets structure. Plan schema for isolated `devjournal_dev`, not `portfolio_blog`; separate runtime and migration grants. Review Markdown/sanitizer dependencies before any installation.

**Acceptance:** config targets `devjournal_dev`; app account is non-root/least privilege; production plan targets `devjournal_prod`; schema outline includes approved Article fields/status and one category; storage is outside web root; no secrets tracked.

**Verification:** config validation and DB-target guard tests; review grants; PDO/schema integration tests only against an isolated authorized dev DB. Do not create that DB until separately authorized.

## Phase 2 — Public experience

Build responsive shell plus Home, Blog, Article `/blog/{slug}`, Category, Search, About, Contact, and 404. Implement Published-only query paths, newest-first order, nine-item listing, title/excerpt/content search, safe Markdown, and empty states.

**Acceptance:** only Published posts resolve; Draft/missing article gives 404; full Blog pages show nine newest Published posts; search finds only Published content in all three fields and shows no-results state.

**Verification:** route/query tests for ordering, pagination boundaries, search, category, Draft denial, and HTTP 404; Markdown unsafe-HTML tests; desktop/tablet/mobile responsive checks; keyboard/WCAG 2.2 AA review.

## Phase 3 — Administration

Add interactive CLI provisioning for one initial admin; login/logout/password change/manual CLI recovery; dashboard; article create/edit/preview/publish/unpublish/delete; category/profile management; validated featured-image uploads.

**Acceptance:** no public registration; only provisioned admin reaches private pages; transitions and previews honor visibility; invalid upload rejected; timestamps stored UTC; 30-minute inactivity and 8-hour absolute session limits enforced.

**Verification:** tests for auth, hashing, rate limit, sessions/rotation, CSRF, validation, uploads, transitions, preview privacy, and delete behavior; CLI secret-input review; keyboard/accessibility admin-flow review.

## Phase 4 — Release and operations

Require production HTTPS; inject dedicated least-privilege credentials for `devjournal_prod`; define logs/backups/restore and release criteria. Do not use or change `portfolio_blog`.

**Acceptance:** production rejects insecure authenticated use; debug off; secrets absent from source/logs; restore procedure documented; representative routes reviewed against WCAG 2.2 AA.

**Verification:** security config review, non-production deployment and restore rehearsal, full suite, responsive/accessibility manual review, and confirmation practice data is untouched.

## Deferred unless newly approved

Public registration, comments, newsletter, AI features, contact form, scheduled publishing, multiple roles, MFA, and features beyond one category and featured-image scope.
