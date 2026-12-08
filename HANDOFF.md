# Handoff: GREA CLASS sync and paper notebook (updated 8 Dec 2026)

Context for the referee revision of arXiv:2607.25841 (PRD DU15159). Read this before touching the repo.

## Repository

- GitHub: **https://github.com/donofrios/CLASS_GREA** (local remote `origin`). The old URLs
  github.com/zmonneee/CLASS and github.com/zmonneee/CLASS_GREA redirect there; cite the new one in v2.
- Tag `v1-arxiv` = commit 6cb919d (code and chains of arXiv v1, July code).
- `main` = v2: corrected CLASS, V2 chains, paper notebook.

## State

1. `class_public-3.3.4/` matches the corrected Stanage version. Changed files: `source/background.c`,
   `include/background.h`, `python/classy.pyx`, `python/cclassy.pxd`, `python/classy.cpp`
   (local July copies `*.july`, git-ignored).
2. The fix (`background_grea_precompute`): input H0 is the physical rate; fiducial densities are
   s*Omega_phys with s = E(1)^2 solved self-consistently (secant/bisection); `H0_grea = H0/E(1)` is
   the fiducial H0; `alpha = g/(E(1) tau(1))`. classy exposes `alpha_grea` and `E1_grea` via
   `get_current_derived_parameters`.
3. Mac rebuild: **done**. `.venv` recreated (same 69 packages, editable classy from this folder);
   Jupyter kernel `class-grea-venv` points to `CLASS_GREA/.venv/bin/python`. Checks on the Mac:
   `scripts/validate_grea.py` 18/18 gates pass; H(z=0) = 70.0000004 for input 70; `H0_fiducial`
   printed nonzero; alpha_grea vs g/(H0 eta0/c): 1.0e-3 with one massive nu, 1.3e-9 with N_ncdm=0.
   classy's default base_path resolves one level too high: always pass `base_path` (the notebook does).
4. v1 chains (`ANALYSIS/grea_Run*`, `lcdm_*`) were produced with the July code; kept for the v1
   comparison only.
5. Run2: **done**. `ANALYSIS/grea_paper_figures.ipynb` (one notebook for all figures and tables) runs
   top to bottom on the V2 chains in ~4 min with the c_s^2 cache, ~37 min without. Outputs go to
   `ANALYSIS/figs/paper_run2/` (git-ignored). The configuration cell is the only place that names
   chains. Defaults: `ALPHA_MODE="chain"` (chains' alpha_grea; agrees with the Python mirror to
   8e-8, the 8-digit chain rounding), `CHI2_ROW="chi2"` (likelihood chi2), `MINIMIZER_POLICY="paired"`.
   - V2 chains: `ANALYSIS/greaV2_Run1..Run11`; LCDM: `LCDM_Run1_PP+DESI+BBN`, `LCDM_Run4_PPS+DESI+BBN`
     (CAMB, 3 degenerate massive nu, PArthENoPE BBN: Delta chi2 footnote a), `LCDM_Run10_CMBcomp+PP+DESI`,
     and the CLASS LCDM chains `lcdm_CMB-SPA`, `lcdm_CMB-SPA+PP+DESI`, `lcdm_CMB-SPA+PPS+DESI`,
     `lcdm_CMB-SPA+DESDovekie+DESI`.
   - CMB-SPA+DESI, CMB-SPA+PP, CMB-SPA+DD have no LCDM chain: chi2_LCDM is backed out from v1
     (chi2_min of the v1 GREA chain minus the v1 Delta chi2; footnote b).
   - Delta chi2 (chain minima): PP+DESI+BBN -4.727, PPS+DESI+BBN -1.148, CMB-SPA -2.111,
     CMB-SPA+DESI +0.722, CMB-SPA+PP +0.385, CMB-SPA+PP+DESI +1.199, CMB-SPA+PPS+DESI -2.330,
     CMB-SPA+DD -1.075, CMB-SPA+DD+DESI -1.254, CMBcomp+PP+DESI (Table III) -0.421.
   - Fig 12: max |dC_ell/C_ell| TT(ell<=30) 1.521%, phiphi 0.179%, BB 0.019% (Appendix B "below 1.6%" holds).
   - ln B: "---" until `ANALYSIS/evidences_run2.json` exists (below).

## What Dong Ha must deliver

### 1. Minimizer, GREA and LCDM of each column

- For every column that has (or will have) an LCDM chain, run Cobaya's minimizer for **both** GREA and
  LCDM, with the run's own `chains.updated.yaml` settings, **starting from the chain best fit** (the
  sample with the lowest `minuslogpost`). Roots: the `grea` and `lcdm` entries of `RUNS` / `EXTRA_RUNS`
  in the notebook's configuration cell.
- Acceptance: the likelihood chi2 of the result (the `chi2` column of `<root>.minimum.txt`) must be
  **below the chain minimum** of the `chi2` column; the notebook's Section 3 prints both. A posterior
  minimizer can fail this because of the Gaussian priors (tau, Tcal, BBN): the existing v1 LCDM
  minimum for CMB-SPA+PP+DESI has chi2 = 2027.76 against a chain minimum of 2023.87. Minimizing the
  likelihood only (Cobaya minimizer option `ignore_prior: True`) targets the quantity Delta chi2 uses.
  The old `.minimum` files in `lcdm_CMB-SPA+PP+DESI` and `lcdm_CMB-SPA+DESDovekie+DESI` fail this
  test and must be replaced.
- The `chi-sq` header line of `<root>.minimum` is 2*minuslogpost (priors included): the notebook does
  not use it.
- Commit the outputs **inside the run folders**, next to the chains: `<root>.minimum.txt` (required),
  `<root>.minimum`, `<root>.minimize.input.yaml`, `<root>.minimize.updated.yaml`. For example
  `ANALYSIS/greaV2_Run3_CMB-SPA+PP+DESI/chains/chains.minimum.txt`.
- With `MINIMIZER_POLICY="paired"` the notebook uses minimizer values for a column only when GREA and
  LCDM both have one, and prints the source (minimizer / chain min) per run.

### 2. Evidences: `ANALYSIS/evidences_run2.json`

```json
{
  "PP+DESI+BBN":     [0.47, 0.02, 0.02],
  "CMB-SPA":         [1.01, 0.36, 0.51]
}
```

- Keys: the run keys of `RUNS` / `EXTRA_RUNS` exactly (PP+DESI+BBN, PPS+DESI+BBN, CMB-SPA,
  CMB-SPA+DESI, CMB-SPA+PP, CMB-SPA+PP+DESI, CMB-SPA+PPS+DESI, CMB-SPA+DD, CMB-SPA+DD+DESI,
  CMBcomp+PP+DESI). Unknown keys stop the notebook.
- Values: `[lnB, err_up, err_dn]`, lnB = ln Z_GREA - ln Z_LCDM, errors as positive numbers. Equal
  errors print as `lnB \pm err`; missing runs print "---".

## Open items

- Columns without an LCDM chain (CMB-SPA+DESI, CMB-SPA+PP, CMB-SPA+DD) keep the v1-derived LCDM chi2
  until LCDM chains (or minimizations) exist for them; add them to `RUNS` when they do.
- `.venv.old` (the pre-rebuild environment) can be deleted once the new `.venv` is trusted.

## Conventions

- Diagnose with a number before editing; report numbers, not impressions.
- Do not modify chains or delete files without asking.
- Do not commit `*.july`, `.DS_Store`, build products, caches, `figs/paper_*`, executed notebooks
  (all git-ignored). Ask Simone before pushing.
