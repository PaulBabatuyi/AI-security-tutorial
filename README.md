# AI Security Tutorials

A Zensical-powered publication of technical tutorials on AI-agent security.

**Published tutorial:** ASI02 — Tool Misuse and Exploitation (publication candidate 1.0-rc).

**Planned topics:** ASI03 and ASI06. Their scopes will be verified against the relevant primary taxonomy before publication.

## Local development

Requires Python 3.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install zensical==0.1.8
zensical serve
```

Build the static site:

```bash
zensical build --clean
```

The generated site is written to `site/`.

## Publishing

GitHub Actions runs a **build validation only** when changes are pushed to `main` or a pull request targets `main`. It does not deploy the site.

GitHub Pages is configured to publish from the `gh-pages` branch, using the branch root:

1. Build the site from the documentation source checkout with `zensical build --clean`.
2. Check out or switch to the publication repository's `gh-pages` branch.
3. Sync the *contents* of the generated `site/` directory into the root of the `gh-pages` checkout. For example, from the publication checkout, replace the source path below with the location of your documentation checkout:

   ```bash
   rsync -a --delete \
     --exclude='.git' \
     --exclude='.nojekyll' \
     /path/to/AI-security-tutorial-pages/site/ ./
   touch .nojekyll
   ```

4. Review the changes, commit them, and push `gh-pages` to origin.

The expected site URL is https://paulbabatuyi.github.io/AI-security-tutorial/.

## Repository boundaries

This repository contains the public-facing technical tutorials and publication documentation. Practical labs, extended test harnesses, experiments, and working research records are maintained separately from this publication. The tutorials must remain understandable from their public content and cited sources; private research assets are not required reading or reproduction dependencies.
