# Architecture

## Stack and flow

Use HTML5, CSS3, vanilla JavaScript, native PHP, MySQL/PDO, PHP sessions, Composer, and lightweight MVC. Server-render HTML by default; JavaScript is progressive enhancement. Do not add a full-stack framework. Front controller loads validated config, dispatches centralized routes, and applies middleware. Thin controllers validate requests and call services; services enforce use cases; repositories encapsulate PDO; views render escaped semantic HTML. Use POST/Redirect/GET for successful mutations.

```text
app/{Controllers,Middleware,Repositories,Services,Support,Views}/
app/Console/Commands/                 # provisioning and recovery CLI
config/{app.php,database.php,routes.php}
public/{index.php,assets/{css,js,images}/}
storage/{logs/,uploads/}              # outside document root
vendor/                                # Composer-managed and ignored
docs/
.env.example
composer.json
```

## Database boundary and model

Local DB: `devjournal_dev`; future production DB: `devjournal_prod`. `portfolio_blog` is existing practice data: DevJournal must not connect to, migrate, modify, or delete it. Use a dedicated runtime MySQL account with limited grants, never root. Separate migration privileges/operator from runtime credentials; exact grants are open. `.env.example` has blank username/password placeholders.

Conceptual entities: Administrator, Article, Category, Profile. Article fields: title, unique slug, excerpt, Markdown source, featured-image reference, one category, author, Draft/Published status, and UTC timestamps. Define constraints/indexes for slugs, status/date ordering, and search after version/query decisions. One category per article needs no join table. Schema/migration execution is outside this documentation change.

Use PDO exception mode and bound values; allowlist identifiers/sort expressions; disable emulated prepares where supported and verified. Centralize Published-only visibility predicates across routes, search, category lists, snippets, and any future feeds. Blog returns nine newest Published items per page. `/blog/{slug}` resolves Published only; Draft/missing is 404.

## Markdown and uploads

Store Markdown source. Select a maintained Composer parser; disable raw HTML and sanitize generated HTML using a reviewed allowlist. Do not parse Markdown with regex. Parser/sanitizer packages and versions remain unresolved; install nothing as part of docs work.

Store uploads outside public document root. Validate extension, content/MIME, size, and dimensions server-side; generate opaque filenames, prevent executable handling, and serve only validated image types. Allowed formats, limits, transforms, storage, deletion, and delivery method are unresolved.

## CLI, authentication, and sessions

Interactive CLI command provisions the one initial administrator; manual CLI command resets a password. Read secrets without echo where supported; avoid args, shell history, logs, and process listings for passwords. Hash with PHP password APIs. Web login, logout, password change, CSRF on mutations, validation, and admin authorization are required. Enforce login rate limits; thresholds/storage remain open.

Expire sessions after 30 minutes inactivity or 8 hours absolute. Rotate ID on login/privilege change; disable URL session IDs; use cookie-only IDs, `HttpOnly`, a selected `SameSite`, and `Secure` under production HTTPS. Production HTTPS is mandatory. Never log secrets/tokens/session IDs. Disable debug in production.

## Configuration and verification

`.env.example` points to `devjournal_dev`, contains no credentials, and is not production config. `.env` remains untracked. Dotenv mechanism is unresolved; host-provided environment variables are valid for production. Never use root app credentials.

Use phase-specific acceptance checks and automated tests where practical. Test framework is unresolved. Cover route/query visibility, auth/session, CSRF, validation/output safety, uploads, and accessibility. See roadmap gates.

## Open architecture decisions

PHP/MySQL versions; parser/sanitizer packages; CLI command names/operator; DB grants and migration workflow; search indexing strategy if SQL is insufficient; upload policy; cookie `SameSite`; rate-limit thresholds/storage; log retention, backup/restore, host, CI, test framework, and production secret delivery.
