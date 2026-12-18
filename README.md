# Minimax Mistake Bounds for Noisy Online Classification via Littlestone Growth

Jacob Crainic (University of Florida), Brandon Yee (Boston University). Nyx(ius) Labs.

Preprint, not peer reviewed. The paper is in `paper/main.tex` (compiled: `paper/main.pdf`).

## Abstract

How many mistakes, in expectation, must an online learner make when each label it observes is flipped with probability at most eta < 1/2 and its mistakes are counted against the true labels? Ben-David, Pal and Shalev-Shwartz (2009) left open a lower bound for arbitrary classes. At every fixed noise rate the minimax value is P = min{T, d + ln G(T)/lambda_eta} up to a factor that depends only on eta, where T is the horizon, d the Littlestone dimension, G(T) the largest number of realizable paths of a depth-T tree and lambda_eta = (1-2 eta) ln((1-eta)/eta). The lower bound holds for every class and horizon, and a hybrid learner built on a Bayes mixture over a smallest cover makes at most 5.26 P expected mistakes.

(Abridged and written in plain text; the full abstract is in the paper.)

## Contents

- `paper/main.tex`, `paper/arxiv.sty`, `paper/main.pdf`: the paper, one LaTeX file with the preprint style file. Build with `cd paper && tectonic main.tex` (or pdfLaTeX, three passes).
- The paper is self-contained; there are no accompanying scripts.
- `CITATION.cff`, `.zenodo.json`: citation and Zenodo metadata.

## Licence

Paper text and figures: CC BY 4.0 (`LICENSE`). Code in `scripts/`: MIT (`scripts/LICENSE`).

## Citation

Zenodo record: https://doi.org/10.5281/zenodo.25400143 (v1.0.0, deposited from the files in this repo). See `CITATION.cff`.
