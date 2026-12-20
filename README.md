# Ecommerce project documentation

This repository is the documentation website for the ecommerce project. The application code lives in [AndaruHP/java-ecommerce](https://github.com/AndaruHP/java-ecommerce). This site explains how that backend works. It does not contain the application code.

The site is written in Markdown and built with [Zensical](https://zensical.org/), using an `mkdocs.yml` file in Material for MkDocs format.

## Preview locally

You need Python 3.11 or newer.

On Windows (PowerShell):

```powershell
python -m venv .venv
.\.venv\Scripts\activate
pip install -r requirements.txt
zensical serve
```

On macOS or Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
zensical serve
```

Then open [http://localhost:8000](http://localhost:8000). The preview rebuilds when you edit files under `docs/`.

## Build

```powershell
zensical build --clean
```

The generated site is written to `site/`. That folder is git-ignored.

To fail the build on warnings (broken links, for example):

```powershell
zensical build --clean --strict
```

## Publishing

GitHub Pages is the intended host. Publishing is not set up yet: the GitHub repository has not been created, and nothing has been pushed. When that happens, enable Pages with source **GitHub Actions**. The workflow in `.github/workflows/docs.yml` builds on every push and deploys only from `main`.
