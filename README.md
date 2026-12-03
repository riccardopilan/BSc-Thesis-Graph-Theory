# BSc Thesis: The Four Color Theorem – History and Proofs

**Degree:** BSc in Mathematics, Department of Mathematics "Tullio Levi-Civita", University of Padova (UniPD)  
**Author:** Riccardo Pilan  
**Advisor:** Prof. Manuel Francesco Aprile  
**Academic Year:** 2023–2024  

**[Download the Full Thesis (Italian) – PDF](Pilan_Riccardo.pdf)**  
**[Download the Defense Presentation Slides (Italian) – PDF](Presentazione_Pilan_Riccardo.pdf)**

---

## Overview

This thesis covers the history and mathematical structure of the Four Color Theorem, from Francis Guthrie's 1852 conjecture to modern computer-assisted proofs. It traces the early flawed attempts by Kempe (1879) and Tait (1880), the structural contributions of Birkhoff, Whitney, and Heesch, Appel and Haken's 1976 proof, and the simplified 1996 proof by Robertson, Sanders, Seymour, and Thomas.

The first part formalizes the reduction from planar map coloring to vertex coloring via dual graphs, introducing planarity, Kuratowski's Theorem, Euler's Formula ($V - E + F = 2$), and the restriction of minimal counterexamples to triangulations.

The main proofs examined in the thesis are:
- **Kempe's Error and the Five Color Theorem:** Reconstruction of Kempe's inductive argument via Kempe chains, an explanation of why simultaneous color swapping fails in the degree-5 case using the Fritsch Graph as a minimal counterexample, and a complete proof of Heawood's Five Color Theorem ($\chi(G) \le 5$).
- **The 1996 Proof (Robertson, Sanders, Seymour, and Thomas):** Analysis of the proof by contradiction based on three results:
  - **Theorem 1 – Internal 6-Connectivity (Birkhoff, 1913):** *Every minimal counterexample is an internally 6-connected triangulation.*
  - **Theorem 2 – Reducibility:** *No minimal counterexample contains one of the 633 good (reducible) configurations.* The thesis defines configurations, ring-size, free completions, consistency, D-reducibility, and C-reducibility (with safe reducers), working through the explicit reduction of the Birkhoff Diamond.
  - **Theorem 3 – Unavoidability:** *Every internally 6-connected triangulation contains a good configuration.* Using 32 discharging rules and total charge conservation ($\sum_{v \in V(T)} \Theta_T(v) = 120$), at least one vertex ends up with positive charge, which forces one of the unavoidable configurations in its neighborhood.

The final chapter looks at related open problems and generalizations, such as Hadwiger's Conjecture and chromatic polynomials, along with the debate around computer-assisted proofs in mathematics.

---

## Repository Structure

- `Pilan_Riccardo.pdf` – Complete BSc thesis (Italian).
- `Presentazione_Pilan_Riccardo.pdf` – Defense presentation slides (Italian).
- `latex/` – LaTeX source files (`Tesi.tex`, `Presentazione.tex`, `bibliografia.bib`) and graphic assets needed for compilation.

### Compilation

To compile the thesis from `latex/` (uses `biblatex`/`biber` and the `frontespizio` package, which requires compiling the auto-generated `Tesi-frn.tex` after the first pass):

```bash
cd latex
pdflatex Tesi.tex
pdflatex Tesi-frn.tex
biber Tesi
pdflatex Tesi.tex
pdflatex Tesi.tex
```

To compile the defense slides:

```bash
cd latex
pdflatex Presentazione.tex
pdflatex Presentazione.tex
```
