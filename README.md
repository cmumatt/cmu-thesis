Carnegie Mellon University Thesis Template (Matt Davis Edition)

A battle-tested LaTeX template for doctoral dissertations and master's theses at Carnegie Mellon University.

This template builds on the CMU thesis style guidelines and modernizes it for TeX Live and Overleaf so you can clone the repository and start writing immediately.

## Quick Start

### Option A: Overleaf
1. Create a new project on Overleaf and upload the files.
2. Set the main document to `main.tex`.
3. Click Recompile.

### Option B: Local
Using `latexmk`:
```bash
latexmk -pdf main.tex
```

Using `pdflatex` + `bibtex`:
```bash
pdflatex main
bibtex main
pdflatex main
pdflatex main
```

