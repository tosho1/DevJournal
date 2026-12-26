# Product Requirements Document

## Purpose and users

DevJournal presents a developer profile and technology writing through a responsive editorial site, with a private area for one initial administrator. Public readers need no account. The administrator is provisioned through an interactive CLI flow.

Local app data uses `devjournal_dev`; production is planned for `devjournal_prod`. Existing `portfolio_blog` is practice data and must remain untouched and unused by DevJournal.

## Public requirements

- **PUB-01 Home:** landing page and main navigation; exact sections/featured rule open.
- **PUB-02 Blog:** nine articles per page, newest Published first.
- **PUB-03 Article:** route `/blog/{slug}`; only Published slugs resolve. Draft or missing slugs return appropriate 404.
- **PUB-04 Category:** show one category’s Published articles; one category per article initially.
- **PUB-05 Search:** search Published title, excerpt, and content; provide an empty-results state. Drafts and their snippets are excluded.
- **PUB-06 About:** show public profile.
- **PUB-07 Contact:** informational page, no form.
- **PUB-08 404:** designed not-found page and correct HTTP status.

## Articles and administration

Article fields: title, unique SEO-friendly slug, excerpt, Markdown content, featured image, category, author, Draft/Published status, and timestamps. Store timestamps in UTC. Admin can create, edit, preview, publish, unpublish, and delete. Draft content must never be reachable via public routes, lists, categories, search, snippets, or feeds. Support featured-image uploads with server-side validation.

Admin scope: one initial administrator; interactive CLI provisioning; secure web login/logout and password changes; manual CLI password recovery; admin-only dashboard, category management, and profile management. No public registration. Dashboard content, exact profile fields, and category deletion/reassignment behavior are open.

## Security and quality

Use PDO prepared statements and a dedicated least-privilege MySQL app account, never root. Use PHP password hashing/verification; never store plaintext. Apply CSRF protection and server-side input validation; escape output by context. Enforce login rate limiting. Sessions expire after 30 minutes inactive and at 8 hours maximum; rotate IDs after authentication; use secure cookies. HTTPS is required in production. Safely render Markdown with raw executable HTML disabled/sanitized. Validate uploads on the server. Target WCAG 2.2 AA across desktop, tablet, and mobile. Store timestamps in UTC. Do not access, modify, or delete `portfolio_blog`.

## Exclusions

Public registration, comments, newsletter, AI features, contact form, and public password recovery.

## Acceptance criteria

- Specified routes and admin flows respect public/admin authorization.
- Blog pages contain nine newest Published articles when available; no Draft is public.
- Article URL is `/blog/{slug}`; slugs are unique; missing/Draft article returns 404.
- Search matches title, excerpt, and content for Published articles only and has an empty state.
- Unsafe/invalid uploads are rejected; Markdown renders without executable unsafe HTML.
- Passwords are hashed; prepared statements, CSRF, validation, rate limits, session expiry, least-privilege DB access, and production HTTPS are verified.
- Persisted timestamps are UTC. Key flows meet responsive requirements and WCAG 2.2 AA checks.

## Open decisions

Home sections/featured rule; category URL/order/empty state; pagination and search pagination; slug normalization/collision/old URL behavior; deletion soft vs hard, confirmation and image cleanup; image formats/size/dimensions/storage/transforms; author identity, excerpt constraints, Markdown feature subset; CLI command names/operator/password policy and no-echo input; rate-limit thresholds/reset and cookie `SameSite`; dashboard contents; profile fields; display timezone/locale; exact PHP/MySQL versions, host, secret injection, backup/restore, log retention; migration and DB-grant operator.
