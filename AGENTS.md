# Repository Guidelines

## Project structure

This repository contains a Russian-language LaTeX diploma on virtual machine placement in data centers. `main.tex` assembles the document and controls chapter order.

- Put chapter text in `chapters/`. To add a second chapter, create `chapters/chapter2.tex` and add `\input{chapters/chapter2}` after the first chapter in `main.tex`.
- Edit the title page and bibliography layout in `pages/`. Set title-page metadata, fonts, and optional package flags in `config.tex`. Define reusable commands in `macros.tex`.
- Store figures in `images/` and background reading in `docs/`. Add citation records to `references.bib`. To render the bibliography, set `\bibtrue` in `config.tex` and install Biber and the `biblatex-gost` styles.

## Research scope and method

- Use the thesis title in `README.md`. The title in the October correspondence was preliminary.
- Use the publications listed in `docs/Selecting_sources_for_choosing_a_diploma_topic.pdf` for Chapter 1. Review existing methods, then justify the chosen methods and outline the remaining research stages. Reserve experimental results for later chapters.
- Extend the baseline to study the trade-off between power and link utilization. The agreed research stages are to apply particle swarm optimization to placement and routing, compare its solutions against exact solutions on small instances, and validate the selected solutions through network simulation in ns-3. Keep greedy placement as a comparison method.
- For each optimization problem, identify inputs, outputs, objectives, constraints, algorithm parameters, and how those parameters are chosen or evaluated. The earlier 3–5-page, 12–20-source assignment was the topic-selection review in `docs/`.

## Build and preview

Run these commands from the repository root with `latexmk` and XeLaTeX installed. On Linux, the document uses Liberation Serif and Liberation Mono.

```sh
mkdir -p build
latexmk -xelatex -shell-escape -outdir=build -interaction=nonstopmode -file-line-error main.tex
```

Open `build/main.pdf` to review the result. Add `-pvc` to the `latexmk` command to rebuild as you edit.

## LaTeX conventions

Keep this contributor guide in English. Write thesis prose and source comments in Russian. Use `\unnsection` and `\unnsubsection` for unnumbered headings that belong in the table of contents. The repository has no configured formatter or linter.

## Thesis style and formatting

- Use four spaces per nesting level in LaTeX source, following `pages/titlepage.tex`. Indent subordinate headings and paragraphs one level under their parent heading. Inside environments, display equations, and conditionals, indent the contents one further level and align the closing command with the opening command.
- Center all top-level headings, including the table of contents, introduction, chapters, and bibliography. Omit standalone section numbers in headings and contents entries. Start each chapter with `\thesischapter{title}` to include the chapter number in its title and retain subsection numbering such as 1.1. Set heading alignment in `main.tex`.
- Center page numbers in the header. Count the title page and table of contents in the pagination, but hide their page numbers.
- Use em dashes sparingly. When a list of definitions or omitted verbs would require several dashes, rephrase the passage or split it into sentences.

## Citations and bibliography

- Format entries in `references.bib` according to GOST R 7.0.100–2018. Check titles and author or editor credits against the publication. For articles, include the journal or proceedings title, year, issue where applicable, and page range or article number. For books, include publication details, page count, and ISBN if assigned. [GOST R 7.0.100–2018](https://protect.gost.ru/gost/details/389dfd5a-535a-458a-81c3-14b729b1cee1)
- Follow GOST R 7.0.5–2008 for citations. Number sources in order of first citation. Use `~\cite{key}` for a bracketed reference and `~\cite[25]{key}` to cite a specific page. [GOST R 7.0.5–2008](https://protect.gost.ru/gost/details/2eef7820-44bc-49a4-bf1f-fe51c54039dc)
- For online documents, also follow GOST R 7.0.108–2022. Put the address of the cited version in `url`, the actual access date in `urldate` as `YYYY-MM-DD`, and the DOI in `doi` when available. [GOST R 7.0.108–2022](https://protect.gost.ru/gost/details/df775619-cc9b-4cea-af6e-83e31a0aab9e)
- After building with Biber, check citations and bibliography entries in the PDF. Preserve prescribed punctuation, including dashes between elements of the bibliographic description.

## Validation

PDF compilation is the automated check for pushes and pull requests to `main`. There is no separate test suite or coverage target. Check `build/main.log` for unresolved references and inspect changed pages for clipping, page numbering, and table-of-contents entries. GitHub Actions uploads the result as the `compiled-pdf` artifact.

## Commits and pull requests

Recent commits use short descriptive subjects, usually in Russian. Follow that style and keep each commit focused. In the pull request, identify the affected chapters or pages and describe how you checked the PDF. For layout changes, point reviewers to the relevant page in the build artifact.
