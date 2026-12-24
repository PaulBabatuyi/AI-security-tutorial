# AI Security Tutorials

A Zensical-powered publication of technical tutorials on AI-agent security.

**Published tutorial:** ASI02 — Tool Misuse and Exploitation (publication candidate 1.0-rc).

**Planned topics:** AIO3 and AIO6. Their scopes will be verified against the relevant primary taxonomy before publication.

## Local development

Requires Python 3 and Zensical.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install zensical
zensical serve
```

Build the static site:

```bash
zensical build --clean
```

The generated site is written to `site/`.

## Publishing

The GitHub Actions workflow builds the site and deploys it to GitHub Pages when changes are pushed to `main`. In the repository settings, configure **Settings → Pages → Build and deployment → Source → GitHub Actions**.

The expected site URL is https://paulbabatuyi.github.io/AI-security-tutorial/.

## Repository boundaries

This repository contains the public-facing technical tutorials and publication documentation. Practical labs, test harnesses, experiments, and research registers are maintained separately in [ai-red-team-labs](https://github.com/PaulBabatuyi/ai-red-team-labs).
