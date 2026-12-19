# DLW-process-maps — training code

Training code for uncertainty-limited process maps in laser direct writing of Sb2S3 thin films:
the physics simulator, the data-generation pipeline, and the quantile-operator / baseline trainers.
Figure-generation, frontier/value-of-information analysis and manuscript-build scripts are not
part of this repository.

## Layout

| Path | Role |
|---|---|
| `dlw/dlw_field_sim.py` | 2-D optical-thermal field solver with JMAK conversion kinetics (41 × 41 grid) |
| `dlw/paths.py` | Path resolution; vendored physics-module loader |
| `dlw/build_grid_dataset.py` | Deterministic grid data set builder |
| `dlw/scan_Pv.py` | Power-speed scan driver |
| `dlw/make_ensemble_dataset.py` | Latin-hypercube ensemble generator (192 parameter sets × 3,000 process points = 576,000 runs, multiprocess) |
| `dlw/train_prob_operator.py` | Quantile neural operator (11 quantile nodes + state head), five seeds, split-conformal calibration |
| `dlw/train_baselines.py` | Gaussian-process quantile baseline, multinomial state baseline, and the two ablations |
| `dlw/test_ea_sensitivity.py` | Regression test: activation energy must reach the JMAK rate integral |
| `_vendor/paper3/` | Read-only physics-module snapshot (material model, FDTD thermal solver, literature parameters) |

## Quickstart

```bash
pip install -r requirements.txt          # numpy pandas scipy scikit-learn torch matplotlib python-docx

# 1. generate the ensemble data set (~4,335 s wall on 16 processes)
python dlw/make_ensemble_dataset.py --params 192 --points 3000

# 2. train the quantile operator (five seeds, ~30 s/seed on GPU)
python dlw/train_prob_operator.py

# 3. Gaussian-process baseline and ablations
python dlw/train_baselines.py

# 4. regression test for the activation-energy fix
python dlw/test_ea_sensitivity.py
```

The ensemble generator writes CSV/NPZ tables under `04_data/` relative to the repository root
(override with the `DLW_ROOT` environment variable); trainers write checkpoints and metrics under
`05_results/dlw/`. Input data files are archived separately — see the manuscript's data and code
availability statement.

## Citation

If you use this code, please cite the accompanying manuscript (see the data and code availability
statement in the Supplementary Information).
