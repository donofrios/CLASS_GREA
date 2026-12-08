# Handoff: GREA CLASS sync and paper notebook (8 Dec 2026)

Context for the referee revision of arXiv:2607.25841 (PRD DU15159). Read this before touching the repo.

## State right now

1. `class_public-3.3.4/` source now matches the corrected Stanage version (checksum of all
   `source/*.c include/*.h python/*.pyx python/*.pxd python/*.py Makefile setup.py` identical to
   `~/Downloads/Copy of class_public-3.3.4`). Files replaced: `source/background.c`,
   `include/background.h`, `python/classy.pyx`, `python/cclassy.pxd`, `python/classy.cpp`.
   The July versions are kept beside them as `*.july`.
2. What the Stanage fix does (`background_grea_precompute`): input H0 is the physical rate;
   fiducial densities are s*Omega_phys with s = E(1)^2 solved self-consistently (secant/bisection);
   `pba->H0_grea = H0/E(1)` is the fiducial H0; `alpha = g/(E(1) tau(1))`. classy exposes
   `alpha_grea` and `E1_grea` via `get_current_derived_parameters`.
3. Verified on a Linux build of the synced source: H(z=0) = input H0 exactly; r_s(rec) equals LCDM
   to 1e-7; `alpha_grea` agrees with g/(H0 eta0/c) to 1e-3 with one massive neutrino and to 4e-9
   with N_ncdm=0 (the GREA ODE treats ncdm as pure matter). With the July code the two differed ~10%.
4. NOT done: nothing has been recompiled on this Mac. `python/classy.cpython-313-darwin.so`
   (17 Jun) and `_classy.cpython-313-darwin.so` (18 Jun) are from the July code.
   The `.venv` editable install of classy points to the OLD path
   `/Users/simonedonofrio/Desktop/CLASS_GREA/class_public-3.3.4`.
5. The v1 chains (ANALYSIS/grea_Run*, lcdm_*) were produced with the July code (verified: local July
   source reproduces their derived params to 1e-8). They are kept for the v1 comparison only.

## Tasks

1. Rebuild CLASS on the Mac in `class_public-3.3.4` with the `.venv` active:
   `make clean && make -j libclass.a && pip install -e .`
   Then check `python -c "import classy; print(classy.__file__)"` points inside this folder, and that
   CLASS with `background_verbose: 2` prints a nonzero `H0_fiducial`.
   Run `scripts/validate_grea.py` and report the gates.
2. Update `ANALYSIS/grea_paper_figures.ipynb` (single notebook for all paper figures and tables) to the
   new code:
   - `grea_alpha_internal` mirrors the JULY ODE. Rewrite it to include the self-consistent
     s = E(1)^2 (vectorised over samples; compare against `alpha_grea` from classy, target < 1e-6).
   - Section 1 asserts mirror == CLASS alpha at g=3.6, h=0.70; the reference value changes with the
     fix, so recompute it from classy instead of hard-coding 1.07938.
   - Default `ALPHA_MODE` for run2 should be "internal" (= CLASS alpha). "legacy" (K = 3.231) only
     reproduces the v1 table from the v1 chains.
   - Figs 1-5 and Fig 12 change with the fix; the c_s^2 cache (`grea_var_cs_cache.pkl`) will be
     invalidated automatically when the best fit changes.
   - Keep the configuration cell as the only place that names chains (RUNS, LN_B, DCHI2_EXTERNAL).
3. Run the notebook top to bottom with the v1 chains and confirm it completes (Table II comparison
   printout at the end of Section 4). Known v1 discrepancies, not bugs in the notebook:
   chi2_min row prints 2*min(minuslogpost) (set CHI2_ROW="chi2" for true chi2);
   CMB-SPA+DD+DESI Delta chi2 recomputes to -6.280 vs -6.198 printed; CMB-SPA R-1 = 0.022.
4. Git: remote `origin` is github.com/zmonneee/CLASS; the paper cites github.com/zmonneee/CLASS_GREA
   (both currently identical at commit 6cb919d, 24 Jul). Do not commit `*.july` files, `.DS_Store`,
   build products or chains without asking. Ask Simone before pushing and which repo(s) to update.

## Conventions

- Diagnose with a number before editing; report numbers, not impressions.
- Do not modify chains or delete files without asking.
