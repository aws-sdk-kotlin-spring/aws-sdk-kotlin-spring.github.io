# aws-sdk-kotlin-spring.github.io

Documentation site for [awskotlin](https://github.com/aws-sdk-kotlin-spring/awskotlin) — AWS SDK for Kotlin integration with Spring Boot. Built with [MkDocs](https://www.mkdocs.org/) and [Material for MkDocs](https://squidfunk.github.io/mkdocs-material/), served at <https://aws-sdk-kotlin-spring.github.io>.

## Local development

```bash
pip install -r docs/requirements.txt
mkdocs serve
```

Then open <http://127.0.0.1:8000>. A strict build check:

```bash
mkdocs build --strict
```

## Deployment

Every push to `main` that touches `docs/`, `mkdocs.yml`, or the workflow runs [`.github/workflows/docs.yml`](.github/workflows/docs.yml), which builds the site and publishes it to the `gh-pages` branch via `mkdocs gh-deploy --force`. GitHub Pages serves that branch.

## Layout

- `mkdocs.yml` — site configuration, theme, and navigation
- `docs/index.md` — home page (hero + service cards)
- `docs/documentation/` — Introduction, Getting Started, S3, Secrets Manager, SQS, SNS
- `docs/assets/` — brand SVGs (from the [assets](https://github.com/aws-sdk-kotlin-spring/assets) repository)
- `overrides/` — Material theme overrides and extra CSS