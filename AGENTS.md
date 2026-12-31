# AGENTS.md

This file guides coding agents and contributors working in this repository.

## Project

Source of the Poweradmin documentation, published at https://docs.poweradmin.org. It is built with MkDocs and the Material theme from `docs/` and `mkdocs.yml`. The site has no version selector: it documents the newest Poweradmin release line, so note which release introduced a feature when it matters. Verify claims against the Poweradmin source (https://github.com/poweradmin/poweradmin): `lib/Version.php` for the current version, `config/settings.defaults.php` for defaults, `sql/` for when a table or column appeared, and `docker-entrypoint.sh` with `docker/scripts/` for what the container does with its environment variables.

## Commands

```bash
pip install -r requirements.txt   # pinned toolchain, the same versions CI uses
./build.sh                        # nav check, mkdocs build --strict, built-site path check
./build.sh serve                  # same, then serve on http://127.0.0.1:8000
npx markdownlint-cli2             # house-style rules, blocking in CI
```

## Layout

- `docs/`: all pages. Sections are Getting Started, What's New (`whats-new/`), Installation, Configuration, User Guide, Operations (`maintenance/`, `operations/`, `advanced/`, `troubleshooting/`), Upgrading (`upgrading/`), Migrating (`migrating/`), API Reference (`api/`), Contributing. Nav section names do not always match directory names.
- `mkdocs.yml`: site config and nav. Every page under `docs/` must be in the nav.
- `build.sh`: local mirror of the CI build.
- `scripts/`: `check_nav.py` (nav and files agree), `check_site_paths.py` (local `src`/`href` in the built site resolve), `gen_settings_reference.py` (generates the settings reference), `check_docker_env.py` (compares `docker-entrypoint.sh` and `docker/scripts/` with `DOCKER.md`).
- `.markdownlint-cli2.jsonc`, `.lycheeignore`: lint rule selection and link-check exclusions.
- `.github/workflows/`: `deploy.yml` (push to `main`: markdownlint, strict build, deploy), `validate.yml` (branches and PRs), `links.yml` (weekly lychee link check), `drift.yml` (weekly, non-blocking drift check against the Poweradmin source).
- `docs/css/extra.css`: custom styling, including blockquote callouts. Swagger UI and GLightbox are vendored under `docs/assets/vendor/` (versions in `README.md`).

## Generated pages

`docs/configuration/settings-reference.md` and `docs/api/openapi.json` (rendered by `docs/api/reference.md`) are generated from the Poweradmin source. Do not edit them by hand. Change the source in the Poweradmin repository and regenerate, or the weekly drift check flags it.

## Markdown rules

CI fails the build on any of these:

- `mkdocs build --strict`: broken links, dead anchors, pages missing from the nav.
- `scripts/check_nav.py`: every `docs/**/*.md` is in the nav and every nav entry exists.
- `markdownlint-cli2`: dash bullets (MD004), four-space nested indent (MD007), blank lines around fences and lists (MD031, MD032). Line length and inline HTML rules are off on purpose.
- No unindented code fence after an ordered list item.

So:

- Use dashes (`-`) for bullets, and put a blank line before every list.
- Indent nested lists by 4 spaces.
- Indent a code fence inside a numbered list by 4 spaces so it stays in the step. An unindented fence ends the list and the next item restarts at 1.

```markdown
1. First step:

    ```bash
    command here
    ```

2. Second step
```

Callouts: both `!!! warning` admonitions and `> **Warning:** ...` blockquotes render. Most pages use the blockquote form; match the surrounding page.

## Content guidelines

- Give version-specific guidance when configuration differs between Poweradmin versions. The configuration file is `config/settings.php` since 4.0.0 (it was `inc/config.inc.php`).
- Include practical examples in configuration docs. Use relative links between pages.
- Put new pages in the matching section, with filenames that follow the nav and existing patterns (for example `v4.0.0.md` for version pages).
- Stage files individually; do not use `git add -A`, because `site/` and editor state sit in the working tree.

### Upgrade documentation

- Non-breaking patch releases: do not create a file. Add a line to "Recent Patch Releases" in `docs/upgrading/index.md`, in the form `- **vX.Y.Z** (Mon YYYY) - Brief description of fixes`.
- Breaking releases and releases with database migrations: create `docs/upgrading/vX.Y.Z.md`, add it to the nav in `mkdocs.yml` under the right version series, and reference it from "Critical Versions with SQL Migrations" in `docs/upgrading/index.md`. Include an overview, key changes, breaking changes, upgrade steps and database migration commands.

## MkDocs configuration

- Theme: Material, with no `overrides/` directory. Custom CSS in `docs/css/extra.css`.
- Validation: `anchors: warn` and `unrecognized_links: warn`, so `mkdocs build --strict` fails on a broken internal link or anchor.
- Markdown extensions: `admonition`, `attr_list`, `md_in_html`, `tables`, `toc` (permalinks), and `pymdownx` (`superfences`, `details`, `inlinehilite`, `highlight`, `tabbed`).
- Plugins: `search` only. Swagger UI and GLightbox are vendored under `docs/assets/vendor/` and bumped by hand; `docs/js/lightbox.js` wraps content images.
- The Swagger iframe uses the root-absolute `/api/swagger.html`, because Zensical rewrites raw-HTML paths and MkDocs does not.

## Deployment

Deployment is automatic: a push to `main` runs `deploy.yml`, which builds with `--strict` and publishes. Do not deploy from a workstation; use the workflow's "Run workflow" button for a manual redeploy.

## Commits

Use semantic commit messages, title only: `type(scope): short description`. A Co-Authored-By trailer for an AI assistant is welcome.
