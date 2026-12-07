## Clean builds and equation examples

Build from the project folder with `latexmk -pdf main.tex`, or use LaTeX Workshop in VS Code. `.latexmkrc` and project-local `.vscode/settings.json` both route generated files into `build/`. The PDF is `build/main.pdf`; auxiliary files and SyncTeX data live there too. The directory is ignored by Git. Source images and plots stay in their existing folders.

To remove intermediate build files while retaining the PDF, run `latexmk -c main.tex` from the project folder.

`sections/equations.tex` demonstrates an aligned derivation with one number, individually numbered aligned equations, a piecewise loss, and lettered subequations. Each includes working labels and references. It uses existing math packages.

## Research-writing examples

- **Restatable theorems:** `sections/theory.tex` uses `\begin{restatable}[Title]{theorem}{minimumtheorem}`. The appendix calls `\minimumtheorem*` to repeat the same statement and original number. Edit only the first statement. Compile at least twice to resolve references. The original theorem still uses the shared section-based counter.
- **Informal statement and named proof:** see the paragraph before the restatable theorem and `\begin{proof}[Proof of \cref{thm:minimum}]` in the appendix.
- **Notation table:** `sections/notation.tex` documents the existing math macros.
- **Algorithms:** `algorithms/gradient-descent.tex` is a complete algorithm float with inputs, output, and numbered lines; `sections/algorithm.tex` demonstrates references to the algorithm and an individual line.
- **Grouped results:** `tables/grouped-results.tex` is a complete table float with grouped headers and decimal-aligned numeric columns. All values are illustrative.
- **Added dependencies:** `thmtools`/`thm-restate`, `siunitx`, `algorithm`, and `algpseudocode` (from `algorithmicx`). Load these before `cleveref`.

## Additional template features

- `sections/abstract.tex` holds the abstract; `sections/appendix.tex` follows the bibliography.
- Complete figure environments live in `figures/workflow.tex`, `figures/loss-curve.tex`, and `figures/side-by-side.tex`. Include each directly from a section; do not wrap it in another figure environment. Plot drawing code stays in `plots/`; `figures/example-diagram.tex` is the reusable diagram drawing.
- `comments.tex` defines `\todo{...}`, `\outline{...}`, `\tocite`, and `\tocite[reference needed]`, plus `\marvin`, `\tatsu`, `\suhas`, `\konwoo`, `\percy`, `\yejin`, and `\nick` (each takes a comment in braces). Set `\draftcommentsfalse` in `main.tex` to hide all annotations in the PDF. Comments remain in the source.
- All theorem-like environments share a counter reset at each section: Theorem 2.1, Lemma 2.2, Proposition 2.3, etc. Definitions, remarks, examples, objectives, and corollaries also advance this counter. Appendix numbering becomes A.1, A.2, etc.
- `promptbox` provides a breakable box with an optional title. See the appendix example.
- Additional packages: `subcaption`, `xcolor`, and `tcolorbox` with its libraries. The side-by-side plots are generic examples generated entirely in LaTeX.
- Selected math helpers were added to `macros.tex`; existing notation is preserved.

# Personal arXiv template

Build `main.tex` (not the individual section files):

```sh
latexmk -pdf main.tex
```

The output is `build/main.pdf`. In VS Code, open `main.tex` and use the LaTeX Workshop build command. Included files have root comments pointing to `main.tex`.

- `main.tex`: document setup, theorem styles, title, abstract, section order, bibliography.
- `macros.tex`: all personal math notation.
- `sections/`: introduction, heading examples, theorem example, and citation/table/figure examples.
- `figures/example-diagram.tex`: editable TikZ training workflow.
- `plots/example-loss.tex`: editable PGFPlots example with illustrative coordinates.

Add sections with `\input{sections/filename}` in `main.tex`. Place image files in `figures/` or `plots/` and use `\includegraphics{filename}`; both folders are in the graphics search path. The included diagram and plot use `\input` because they are LaTeX source.

Install a TeX distribution with mathtools, amsthm, dsfont, and pgfplots (alongside the original template packages). No shell escape is required. The former `theorems.sty` is superseded by the theorem definitions in `main.tex` and notation in `macros.tex`.

`\given` must appear within `\left ... \right`, for example `P\left(Y=1\given X=x\right)`. Use `\norm*{...}` and `\abs*{...}` for automatically sized delimiters.

---


## Description:

The project hosts an aesthetic and simple LaTeX style suitable for "preprint" publications such as arXiv, techrXhiv and biorXiv, etc. 
It is based on the [**nips_2018.sty**](https://media.nips.cc/Conferences/NIPS2018/Styles/nips_2018.sty) style.

This styling maintains the esthetic of NeurIPS but adding and changing features to make it (IMO) even better and more suitable for preprints.
The result looks fairly different from NeurIPS style so that readers won't get confused to think that the preprint was published in NeurIPS. 

### Why NeurIPS? 
Because the NeurIPS styling is a comfortable single column format that is very esthetic and convenient for reading.

## Usage:
1. Use Document class **article**. 
2. Copy **arxiv.sty** to the folder containing your tex file.
3. add `\usepackage{arxiv}` after `\documentclass{article}`.
4. The only packages used in the style file are **geometry** and **fancyheader**. Do not reimport them.

See **template.tex** 

## Project files:
1. **arxiv.sty** - the style file.
2. **template.tex** - a sample template that uses the **arxiv style**.
3. **references.bib** - the bibliography source file for template.tex.


## Handling References when submitting to arXiv.org
The most convenient way to manage references is using an external BibTeX file and pointing to it from the main file. 
However, this requires running the [bibtex](http://www.bibtex.org/) tool to "compile" the `.bib` file and create `.bbl` file containing "bibitems" that can be directly inserted in the main tex file. 
However, unfortunately the arXiv Tex environment ([Tex Live](https://www.tug.org/texlive/)) do not do that. 
So easiest way when submitting to arXiv is to create a single self-contained .tex file that contains the references.
This can be done by running the BibTeX command on your machine and insert the content of the generated `.bbl` file into the `.tex` file and commenting out the `\bibliography{references}` that point to the external references file.

Below are the commands that should be run in the project folder:
1. Run `$ latex template`
2. Run `$ bibtex template`
3. A `template.bbl` file will be generated (make sure it is there)
4. Copy the `template.bbl` file content to `template.tex` into the `\begin{thebibliography}` command.
5. Comment out the `\bibliography{references}` command in `template.tex`.
6. You ready to submit to arXiv.org.


## General Notes:
1. For help, comments, praises, bug reporting or change requests, you can contact the author at: kourgeorge/at/gmail.com.
2. You can use, redistribute and do whatever with this project, however, the author takes no responsibility on whatever usage of this project.
3. If you start another project based on this project, it would be nice to mention/link to this project.
4. You are very welcome to contribute to this project.
5. A good looking 2 column template can be found in https://github.com/brenhinkeller/preprint-template.tex.
