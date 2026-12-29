markdown
# DPRS Theory (v6)

**A Conjectured Discrete Spectral Origin of the Cosmological Constant**  
from Paley-Restricted, Ice-Rule-Colored Causal Dynamical Triangulations,  
with Residual Hierarchical Cutoff Derived from a Primitive Counting Measure  
in the Companion Planar-Reflection Ansatz, Elemental-Seed Hierarchical Complex  
on the Icosahedral Contact Graph, Mide Reverso Diffeomorphism Verification,  
and Optional Adjoint Continuum Completion

**Author:** Ryan Davis, Independent Researcher  
**Date:** December 2026

## Overview
This repository contains the complete DPRS.v6 manuscript, a self-contained Python reproduction script, and the accompanying data tables. All numerical claims are generated from closed discrete rules with no continuous parameters adjusted after the rules are fixed.

The residual hierarchical weight at generation \(N=125\), after the external ledger ratio \(94/81\), saturates
\[
S_{125} = 6.11919765128 \times 10^{-124}
\]
(in Planck units) and is identified with \(\Lambda_{\rm TM}\).

## Contents
- `dprs.tex` — full LaTeX manuscript
- `dprs_reproduce.py` — exact reproduction of all residual weights, diffeomorphism checks, and spectral surrogates
- `data/` — Markdown versions of Tables 1, 2, D2 and the Residual Ledger
- `requirements.txt` — Python dependencies

## Quick Start
```bash
pip install -r requirements.txt
python dprs_reproduce.py
Expected output includes the saturated residual 
6.11919765128
×
10
−
124
6.11919765128×10 
−124
  and the ~93% variance reduction under the Mide reverso map.

Compilation
bash
pdflatex dprs.tex
Citation
Davis, R. (2026). A Conjectured Discrete Spectral Origin of the Cosmological Constant… [GitHub repository]. https://github.com/YOURUSERNAME/dprs-theory

Status
Public timestamp deposit. All discrete rules are closed. Continuum and Lorentzian conditions under the Mide Reverso Diffeomorphism are verified on the residual dataset. Free-energy claims remain conjectural.

License
CC0 1.0 Universal – Public Domain Dedication

## Companion work

**Black-hole information-paradox reorganization**  
A companion manuscript reframes the black-hole information paradox as a hierarchical reorganization process that uses the same discrete Paley–ice-rule residual, elemental-seed complex, and interstice-preserving quadratic (Mide) diffeomorphism verified in this repository. The locked residual at generation 125 is identified with the cosmological term in both constructions.

Repository:  
https://github.com/Ryan4Davis/black-hole-info-paradox-dprs

The black-hole manuscript cites the residual and diffeomorphism verification performed here; all numerical claims remain those of the closed discrete rules supplied in this repository.
