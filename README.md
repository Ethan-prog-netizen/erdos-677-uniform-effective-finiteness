# Uniform Effective Finiteness for Erdős Problem #677 (All k >= 7, Both Parities)

**Author:** Ethan Cheung Wang  
**Release:** v1.2 (December 15, 2026)  
**Problem:** Erdős Problem #677 (`lcm(m+1,...,m+k) != lcm(n+1,...,n+k)` for `k >= 2`, `m >= n+k`)  
**Scope:** Verified conditional effective finiteness ceiling; closes no block length `k >= 7` by itself.

## Summary of Results
- **Unconditional Uniform Geometric Reduction (All `k >= 7`, Both Parities):** Removes the even-`k` parity obstruction by folding the centered block polynomial `F_k(T) = H_k(T^e)` (`(e,d) = (1,k)` for odd `k`, `(2,k/2)` for even `k`), proving unconditionally that `A H_k(U) - B H_k(V) = 0` has at most `d - 3` ordinary affine nodes, is smooth at infinity, is absolutely irreducible by Bézout's theorem (`r(d-r) >= d - 1 > d - 3`), and has geometric genus `g >= (d^2 - 5d + 8)/2 >= 2` (yielding unconditional finiteness for all `k >= 7` by Faltings's theorem).
- **Theorem A (Effective Ceiling, All `k >= 7`, conditional on external `MordellPlaneCurvesProved`):** Combined with the December 2026 effective Mordell theorem stated by Levent Alpöge (Lean 4 proof `MordellPlaneCurves.lean` by anonymous contributor `alpoge-anon-claude`, `project-11`; five-kernel verification checked and hosted by Andrew Sutherland, who verified rather than authored the proof) and our proved coefficient height bound `log max |c| < eta_k = 2k log k`, every collision at `k >= 7` satisfies `e * log(2m + k + 1) <= (15d)^(2e9) * (1 + eta_k) + (15d)^(4e16)`, hence `log m < 2 * (15k)^(4e16)`. This conditional ceiling closes no block length `k >= 7` by itself.
- **Theorem B (Unconditional Smooth Projective Models, `k in {7, 8, 9, 10}`):** Proves unconditionally via modular irreducibility certificates (`p = 19, 7, 17, 17`) and a finite-splitting-field Galois norm argument that all folded projective models for `k = 7, 8, 9, 10` are smooth for every rational ratio `A/B > 1` (covering all `103` raw ratios, `98` nonpower ratios, and `5` power exceptions). Because `Phi_{k,A,B}` has at most `2d + 1` nonzero monomials, each of height `< eta_k`, the sum of coefficient heights is at most `(2d + 1) * eta_k`, yielding the sharper ceiling conditional on Alpöge's smooth-plane statement `EffectiveMordellSharpProvedA` (Lean 4 proof by `alpoge-anon-claude`, `project-03`; checked by Sutherland).
- **Even-`k` Central-GCD Obstruction:** Documents `g^2 | (A - B) F_k(0) != 0` (`F_8(0) = 11,025`, `F_10(0) = -893,025`) and the folded-shift obstruction `mu = (k^2 - 1)/3` (`H_8(21) = 26,880`, `H_10(33) = 4,718,592`).

## Files in This Release
- `Erdos_677_Uniform_Effective_Finiteness.tex` — Self-contained LaTeX preprint (v1.2)
- `Erdos_677_Uniform_Effective_Finiteness.pdf` — Compiled PDF preprint (pdflatex)
- `Erdos677TheoremsAB.lean` — Pure-`Init` Lean 4.14.0 formalization (`32` theorems, zero imports, `-DwarningAsError=true`, `[]`/`[propext]` axioms only)
- `verify_theorems_ab.py` — Independent SymPy + PARI/GP verification script (`PARI_ALL_103_SMOOTH=1`, `ALL_CHECKS_PASSED=1`)
- `verify_theorems_ab_report.json` — Machine-generated verification output
- `CITATION.cff` — Citation metadata for GitHub and Zenodo
- `SHA256SUMS.txt` — Cryptographic checksums for all release artifacts

## Reproducibility
```bash
# 1. Verify symbolic, ratio-census, and PARI/GP smoothness certificates
python3 verify_theorems_ab.py

# 2. Compile pure-Init Lean 4.14.0 certificate module (zero external dependencies)
lean -DwarningAsError=true Erdos677TheoremsAB.lean

# 3. Rebuild PDF from LaTeX source
pdflatex -interaction=nonstopmode Erdos_677_Uniform_Effective_Finiteness.tex
pdflatex -interaction=nonstopmode Erdos_677_Uniform_Effective_Finiteness.tex
pdflatex -interaction=nonstopmode Erdos_677_Uniform_Effective_Finiteness.tex
```

## Transparent AI Disclosure
Directed, audited, and published by Ethan Cheung Wang. Astra 6.3 contributed the initial geometric reduction blueprint connecting folded plane models to the December 2026 effective Mordell theorems stated by Levent Alpöge; Gemini assisted with independent symbolic/PARI-GP verification, pure-`Init` Lean 4.14.0 formalization, and manuscript assembly. External Lean 4 proofs (`project-11` / `project-03`) were authored by `alpoge-anon-claude` and five-kernel verified (not authored) by Andrew Sutherland.
