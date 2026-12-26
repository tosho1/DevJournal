# DevJournal

DevJournal is a personal developer portfolio and technology blog. The repository currently contains a development placeholder; these docs define the approved product and architecture baseline. No application functionality is implemented by this documentation update.

## Scope

- Public pages: Home, Blog, Article (`/blog/{slug}`), Category, Search, About, Contact, and 404.
- Private admin: one initial administrator, interactive CLI provisioning, login/logout/password changes, manual CLI password recovery, dashboard, and article/category/profile management.
- Articles have Draft and Published states. Admins can create, edit, preview, publish, unpublish, and delete. Blog lists nine newest Published articles per page; Drafts are never public.
- Responsive modern minimalist light-blue editorial design; target WCAG 2.2 AA.
- Approved stack: HTML5, CSS3, vanilla JavaScript, native PHP, MySQL, PDO, PHP sessions, Composer, and lightweight MVC.

## Database boundary

Use `devjournal_dev` locally and plan `devjournal_prod` for production. Preserve the existing `portfolio_blog` practice database and test records: DevJournal must not connect to or change them. Use a dedicated least-privilege MySQL application account, never root. `.env.example` contains placeholders only.

## Docs

- [PRD](docs/PRD.md) · [Architecture](docs/ARCHITECTURE.md) · [Design system](docs/DESIGN_SYSTEM.md) · [Roadmap](docs/ROADMAP.md)

`public/index.php` is a placeholder; routes, schema, and workflows are not implemented. This documentation update did not create a database, change records, install dependencies, or implement code.

## Exclusions

No public registration, comments, newsletter, AI features, or contact form. Contact is informational.
