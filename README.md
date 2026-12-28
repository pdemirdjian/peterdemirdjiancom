# Peter Demirdjian's Personal Website

[![Netlify Status](https://api.netlify.com/api/v1/badges/2880dcbd-41ef-4bba-bbf5-bd7b51008b7e/deploy-status)](https://app.netlify.com/projects/willowy-peony-b2b133/deploys)

This is the source code for my personal website and portfolio.

## About

Personal website built with Hugo, showcasing my work and resume as a Principal DevOps Engineer.

## Development

```bash
# Install dependencies
pnpm install

# Install pre-commit hooks (required for development)
pre-commit install

# Start development server
hugo server

# Build for production
pnpm build
```

Node/pnpm runs the test toolchain and generates `/resume.pdf` from the built resume page using Chromium's print rendering. The PDF includes the same Person contact details as the page. Netlify runs `pnpm build` (Hugo, then the Chromium headless shell, then `scripts/render-resume.mts`; see [ADR-0001](docs/adr/0001-render-resume-pdf-in-netlify-build.md)); Chromium installation or launch errors fail the build. No system packages are installed by the Netlify build command.

`pnpm test` builds the site and PDF locally. Tests parse the PDF with `pdfjs-dist` (a test-only dependency) and check its title, Letter page size, one or two page length, and that it names the current job title and employer from Person. See [`package.json`](package.json) for available test and typecheck commands.

### Visual Regression Tests

The `visual` Playwright project screenshots the home, resume and 404 pages in the light and dark themes and compares them with the baselines committed in `tests/visual.spec.ts-snapshots/`. Font rendering differs between macOS and Linux, so baselines are only generated and compared inside the official Playwright image (`mcr.microsoft.com/playwright`). CI takes the image tag from the `@playwright/test` version in `package.json`, so bumping that dependency is the only edit needed. The `visual` project is excluded from a plain `pnpm test` (`default: false`) and runs only with `--project=visual`.

- **CI**: the `visual` job in `ci.yml` runs on every push and pull request. On failure, its `visual-regression` artifact holds the `-actual` and `-diff` PNGs from `test-results/` and the snapshot directory.
- **Update baselines**: run the *Update visual baselines* workflow (`workflow_dispatch`), download its `visual-baselines` artifact, review the PNGs and commit them to `tests/visual.spec.ts-snapshots/`. The footer year changes each January and the resume's last-updated date changes whenever the resume is committed, so expect to re-baseline then.
- **Locally** (Docker; never generate baselines on the host OS):

  ```bash
  pnpm build
  image="mcr.microsoft.com/playwright:v$(node -p "require('./package.json').devDependencies['@playwright/test']")-noble"
  docker run --rm --ipc=host -v "$PWD":/work -w /work "$image" \
    bash -c 'corepack enable && CI=1 corepack pnpm install --frozen-lockfile && CI=1 corepack pnpm exec playwright test --project=visual'
  ```

  Add `--update-snapshots=all` to regenerate the baselines. The container installs Linux `node_modules` into the mounted checkout, so run `pnpm install` again on the host afterwards.

### Pre-commit Hooks

This project uses [pre-commit](https://pre-commit.com/) to ensure code quality. The hooks will automatically run before each commit to:

- Check for secrets and sensitive data (Gitleaks)
- Validate YAML and JSON files
- Fix trailing whitespace and file endings
- Detect merge conflicts and large files
- Detect private keys

**Installation required:** Run `pre-commit install` after cloning the repository.

## Security

This project runs automated dependency and configuration scanning in CI. See [`.github/workflows/security.yml`](.github/workflows/security.yml) for the source of truth on what runs and when.

See [SECURITY.md](SECURITY.md) for comprehensive security policies and scanning procedures.

## Documentation

- **[AGENTS.md](AGENTS.md)** - Instructions for AI coding assistants and comprehensive development guide
- **[SECURITY.md](SECURITY.md)** - Security policies, vulnerability reporting, and scanning procedures

## License

This website and its content are licensed under the [Creative Commons Attribution-NonCommercial-NoDerivatives 4.0 International License](https://creativecommons.org/licenses/by-nc-nd/4.0/).

### What this means

- ✅ **You can**: Share and redistribute this content with proper attribution
- ❌ **You cannot**: Use this content for commercial purposes
- ❌ **You cannot**: Modify, remix, or build upon this content
- ⚠️ **You must**: Provide attribution and link back to the original

### Source Code

The website's source code (build scripts, configuration files, etc.) may be referenced for educational purposes, but the content and design remain under the above license.

For questions about usage rights, please contact [code@peterdemirdjian.com](mailto:code@peterdemirdjian.com).

## Site operations

Every change to this repository, including agent-generated changes, lands through a pull request and is reviewed by a human before merge.

---

© 2025 Peter Demirdjian. Licensed under [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/).

![Creative Commons License](https://i.creativecommons.org/l/by-nc-nd/4.0/88x31.png)
