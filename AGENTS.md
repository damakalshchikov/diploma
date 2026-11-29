# Repository Guidelines

## Project structure

This repository contains a Russian-language LaTeX diploma on virtual machine placement in data centers. `main.tex` assembles the document and controls chapter order.

- Put chapter text in `chapters/`. To add a second chapter, create `chapters/chapter2.tex` and add `\input{chapters/chapter2}` after the first chapter in `main.tex`.
- Edit the title page and bibliography layout in `pages/`. Set title-page metadata, fonts, and optional package flags in `config.tex`. Define reusable commands in `macros.tex`.
- Store figures in `images/` and background reading in `docs/`. Add citation records to `references.bib`. To render the bibliography, set `\bibtrue` in `config.tex` and install Biber and the `biblatex-gost` styles.

## Build and preview

Run these commands from the repository root with `latexmk` and XeLaTeX installed. On Linux, the document uses Liberation Serif and Liberation Mono.

```sh
mkdir -p build
latexmk -xelatex -shell-escape -outdir=build -interaction=nonstopmode -file-line-error main.tex
```

Open `build/main.pdf` to review the result. Add `-pvc` to the `latexmk` command to rebuild as you edit.

## LaTeX conventions

Write thesis prose and source comments in Russian. Follow the four-space indentation used in nested environments and conditionals. Use `\unnsection` and `\unnsubsection` for unnumbered headings that belong in the table of contents. The repository has no configured formatter or linter.

## Validation

PDF compilation is the automated check for pushes and pull requests to `main`. There is no separate test suite or coverage target. Check `build/main.log` for unresolved references and inspect changed pages for clipping, page numbering, and table-of-contents entries. GitHub Actions uploads the result as the `compiled-pdf` artifact.

## Commits and pull requests

Recent commits use short descriptive subjects, usually in Russian, such as `Материалы по диплому`. Follow that style and keep each commit focused. In the pull request, identify the affected chapters or pages and describe how you checked the PDF. For layout changes, point reviewers to the relevant page in the build artifact.
