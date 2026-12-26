# peterdemirdjiancom

Personal portfolio/resume website. Hugo static site, deployed to Netlify. Node/pnpm runs the Playwright e2e tests and renders `/resume.pdf` in the production build (see `docs/adr/0001-render-resume-pdf-in-netlify-build.md`).

## Constraints

- **License**: CC-BY-NC-ND-4.0 — never modify content for redistribution or commercial use
- **Hugo version**: Pinned via `HUGO_VERSION` in `netlify.toml` — keep local Hugo in sync; major bumps require manual review and testing
- **Professional tone**: Never add casual or unprofessional content
- **Security**: Never remove or weaken security headers in `netlify.toml`
- **Dependencies**: Renovate handles routine updates (including the Hugo pin) — don't manually bump versions unless necessary

## Conventions

- Content is Markdown in `content/`; templates are Hugo layouts in `layouts/`
- Styling lives in `static/css/style.css` — no CSS framework, no preprocessor
- pnpm only — never npm or yarn (Node runs the test toolchain — Playwright, TypeScript, htmlhint, smol-toml, pdfjs-dist — and the resume PDF build step)
- Test locally with `hugo server` before suggesting changes
- Run `pnpm test` (Playwright e2e) before committing site changes

## Key Files

| File | Purpose |
|------|---------|
| `hugo.toml` | Site config, params, nav menus |
| `content/_index.md` | Home page |
| `content/resume.md` | Resume/CV |
| `content/license.md` | License page |
| `layouts/` | Hugo templates (`index.html`, `404.html`, `_default/`) |
| `static/css/style.css` | Site styles |
| `static/images/` | Static assets, served at `/images/` |
| `netlify.toml` | Build command, security headers, redirects |
| `tests/` + `playwright.config.ts` | Playwright e2e tests |
| `scripts/render-resume.mts` | Build step: renders `public/resume.pdf` |
| `package.json` | Playwright deps, Node/pnpm version constraints |
| `renovate.json` | Automated dependency updates |

## Agent skills

### Issue tracker

Issues are tracked in Paperclip (project `peterdemirdjiancom`), via the Paperclip tools. Linear team `PDE` is retired (history kept there); imported issues carry a link back to their Linear original. See `docs/agents/issue-tracker.md`.

### Triage labels

Default label vocabulary — the five canonical role names, verbatim. See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: `CONTEXT.md` at the repo root, ADRs in `docs/adr/`. See `docs/agents/domain.md`.
