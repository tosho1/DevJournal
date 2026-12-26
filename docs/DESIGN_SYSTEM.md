# Design System

## Intent and target

Modern minimalist light-blue editorial design, readable long-form content, and a practical admin workspace. Responsive desktop, tablet, and mobile. Target WCAG 2.2 AA. Palette values are provisional and require contrast verification.

| Token | Value | Use |
| --- | --- | --- |
| `--color-ink` | `#14263D` | Main text |
| `--color-muted` | `#53677D` | Metadata |
| `--color-canvas` | `#F7FAFC` | Page background |
| `--color-surface` | `#FFFFFF` | Cards and controls |
| `--color-blue-100` | `#E5F2FF` | Soft panels |
| `--color-blue-500` | `#286AA6` | Links/primary accent; verify contrast |
| `--color-blue-700` | `#1D527F` | Emphasis/hover |
| `--color-border` | `#D7E2EC` | Dividers |
| `--color-danger` | `#A32632` | Errors |
| `--color-success` | `#216A4A` | Success |

Do not use color alone to communicate state. Include focus, hover, disabled, error, and success cues that work without color.

## Type, content, and layout

Use semantic HTML, clear heading hierarchy, comfortable article line length, and text resizing. Start with system fonts; final font and scale are open. Design mobile-first for desktop/tablet/mobile; listing grid adapts but Blog has nine articles per page. Breakpoints, widths, spacing scale, and image ratios remain open. Markdown output must have navigable semantic headings and safe links/code/lists. Featured images need useful alt text or documented decorative treatment; authoring workflow is open.

## Components

Header/navigation/footer, article cards/metadata, article reading layout, category heading/label, search/results/empty state, buttons, labeled inputs/errors, notices, admin navigation/dashboard, article editor/preview/status controls, category/profile controls, and 404. Show Draft/Published clearly in admin; deletion requires a clear confirmation pattern. Never render Draft publicly. No contact form, comments, public registration, newsletter, or AI UI.

## Accessibility and responsive interaction

Use landmarks, logical headings, skip navigation, visible keyboard focus, keyboard-operable controls, associated labels/errors, status announcements, usable touch controls, and no horizontal page scroll at standard zoom. Meet WCAG 2.2 AA contrast for text/controls/focus in all states. Do not rely on hover. Respect reduced motion when motion exists. Verify representative public and admin flows with keyboard, automated checks, and manual review.

## Open design decisions

Brand mark/tagline and final palette; dark mode; type choices; breakpoints/grid; image crop; nav/footer content; metadata; admin hierarchy; image alt-text workflow; animation policy; final contrast/focus token values.
