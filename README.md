# overtopping-dt-swarm

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25161545.svg)](https://doi.org/10.5281/zenodo.25161545)

Code for the paper **"A physics-informed digital twin with UAV-swarm active sensing for wave-overtopping early warning"** (A. N. El-Shenhabi, 2027, submitted).

The system has three parts:

- **M1, surrogate** (`src/m1.py`, `src/eurotop.py`): EurOtop mean-value prior plus a gradient-boosted residual, with conformalized quantile regression (CQR) intervals. Trained on the CLASH database.
- **M2, digital twin** (`src/sim.py`, class `Twin`): Gaussian-process prior on per-segment biases, Kalman updates from drone observations, and 1-h warnings P(q > q_tol).
- **M3, planners** (`src/sim.py`, `src/env.py`, `src/mappo.py`): fixed sensors, lawnmower, uncertainty-greedy, VoI-greedy, and MAPPO with graph attention (from scratch, or initialized by behavior cloning).

## Quick start

```bash
pip install -r requirements.txt
# put the data in data/ first (see data/README.md)
python src/m1.py                        # surrogate: grouped CV and CQR coverage (edit the path in load())
python src/stage_b2.py data/splash      # field validation, rolling origin
python src/run_baselines.py 200         # swarm baselines on 200 paired storms
python src/sensitivity.py               # one-at-a-time sensitivity (about 5 min on a laptop CPU)
python src/mismatch.py                  # model mismatch and CQR-linked prior (Table 4, about 2 min)
python figures/make_fig_sens.py         # Fig. 6 from results/results_sensitivity.csv
```

MAPPO needs PyTorch and a GPU is recommended. The full pipeline, MAPPO included, is in `notebooks/Paper2_DT_Swarm_MAPPO.ipynb` (Google Colab, T4).

## Main results

| | Value |
|---|---|
| Surrogate RMSE, log10 q (CLASH, series held out) | 1.156 (EurOtop) → 0.574 (EurOtop + residual) |
| CQR 90% interval coverage on unseen series | 90.7% |
| Field, Penzance: CSI of EurOtop-informed GBM vs SPLASH random forest | +0.22 [+0.12, +0.33] |
| Swarm (uncertainty-greedy, 3 drones) vs 3 fixed sensors: CSI | +0.044 ± 0.011 |
| Damage detection, fixed → uncertainty-greedy | 10% → 92% of storms |
| One guided drone vs three fixed sensors: CSI | +0.024 ± 0.010 |
| Two guided drones vs six fixed sensors: CSI | +0.005 ± 0.008 (tie) |
| Greedy vs fixed when truth ≠ twin assumptions (5 cases): CSI | +0.011 to +0.088 |
| Greedy vs fixed with CQR-derived prior (σβ = 1.53): CSI | +0.105 ± 0.017 |
| MAPPO (scratch / BC + PPO) vs uncertainty-greedy: CSI | −0.014 / +0.000 |

Raw per-storm results are in `results/`. Figures can be regenerated with `figures/make_figs.py` (Figs. 1–5 and S1; needs the cached data written by the notebook) and `figures/make_fig_sens.py` (Fig. 6).

## Reproducibility

The storm seeds are fixed: test 1000–1199, validation 20000–20029, training ≥ 100000, expert demonstrations ≥ 300000.

## Citation

See `CITATION.cff` (software DOI: 10.5281/zenodo.25161545). Please also cite the CLASH database and the SPLASH data (McGlade et al., 2025, Ocean Modelling 194, 102510).

## License

MIT
