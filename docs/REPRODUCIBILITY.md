# Reproducibility Runbook

## Scope

This runbook documents the current notebook-based workflow without changing its
research logic. It is intended to make the supplied data, checkpoint, and
notebooks easier to inspect and rerun.

## Prerequisites

1. Create or activate the `PytorchGPU` Conda environment from `environment.yml`.
2. Select the `PytorchGPU` kernel in Jupyter.
3. Start Jupyter from the repository root so every relative path resolves beside
   the notebooks.
4. Confirm the following root-level files exist before running notebooks 03-05:
   `MT1D_Forward.py`, `X_all.npy`, `Y_all.npy`, and `new003.pth`.

## Notebook Contracts

| Notebook | Reads | Produces / purpose |
| --- | --- | --- |
| `01_Generation_and_pairing_of_GRF_samples.ipynb` | Its configured working directory | GRF arrays, pairing outputs, and `Y_all_10000.npy` |
| `02_Structure-Preserving_Layered_Parameterization.ipynb` | `Y_all_10000.npy` | `Y_layered_10000.npy` and layer-count outputs |
| `03_Parallel Frequency-wise Forward Computation.ipynb` | `MT1D_Forward.py` and its configured `model_data.npy` | `X_all.npy` and `Y_all.npy` |
| `04_PCMT_Net_train.ipynb` | `X_all.npy`, `Y_all.npy` | `new003.pth` |
| `05_Test_Experience.ipynb` | `X_all.npy`, `Y_all.npy`, `new003.pth` | Evaluation tables and plots in the notebook output |

The data-generation notebooks use different intermediate filenames. They are
research modules rather than a fully parameterized one-click pipeline. Check and
adapt their configured paths and filenames before regenerating the dataset.

## Minimal Smoke Checks

Run the following in the activated `PytorchGPU` environment from the repository
root before opening a long experiment:

```powershell
python -c "import numpy, scipy, pandas, matplotlib, joblib, torch; print(torch.__version__); print(torch.cuda.is_available())"
python -c "import numpy as np; print(np.load('X_all.npy', mmap_mode='r').shape); print(np.load('Y_all.npy', mmap_mode='r').shape)"
python -c "import MT1D_Forward; print('MT1D_Forward import OK')"
```

Expected array shapes are `(512000, 4, 64)` and `(512000, 2, 64)`.

## Known Reproducibility Boundaries

- The training notebook normalizes response channels by two channel groups,
  whereas the evaluation notebook normalizes all response channels globally.
- The training notebook uses all supplied rows and does not write a persisted
  train/validation/test partition.
- The test notebook evaluates configured groups and noise scenarios, but the
  resulting values are not a substitute for a separately defined held-out test
  protocol.

Keep these boundaries explicit in reports, figures, and future README updates.
