# PCMT-Net for 1-D Anisotropic Magnetotelluric Inversion

Notebook workflow for one-dimensional anisotropic magnetotelluric inversion:
sample generation, forward modeling, Transformer training, and evaluation.

## Environment

Use the `PytorchGPU` Jupyter kernel:

- Python 3.10.13
- PyTorch 2.1.2 with CUDA 11.8
- NumPy, SciPy, pandas, matplotlib, and joblib

```powershell
conda env create -f environment.yml
conda activate PytorchGPU
jupyter lab
```

## Main Files

| File | Purpose |
| --- | --- |
| `01_Generation_and_pairing_of_GRF_samples.ipynb` | Generate and pair GRF samples |
| `02_Structure-Preserving_Layered_Parameterization.ipynb` | Convert samples to layered models |
| `03_Parallel Frequency-wise Forward Computation.ipynb` | Generate MT responses with `MT1D_Forward.py` |
| `04_PCMT_Net_train.ipynb` | Train PCMT-Net and save `new003.pth` |
| `05_Test_Experience.ipynb` | Load weights and evaluate results |
| `X_all.npy` | MT response data, shape `(512000, 4, 64)` |
| `Y_all.npy` | Anisotropic resistivity models, shape `(512000, 2, 64)` |
| `new003.pth` | Trained PCMT-Net weights |

`X_all.npy` and `Y_all.npy` are not included in the GitHub repository because of
their size. Generate them with notebooks 01-03 or place the prepared files in the
project root before training or evaluation.

## Run Order

Open the notebooks from the project root and run them in this order:

1. Generate and parameterize samples: notebooks 01 and 02.
2. Run forward modeling: notebook 03. Keep `MT1D_Forward.py` in the same folder.
3. Train the model: notebook 04.
4. Evaluate the supplied or newly trained weights: notebook 05.

See `requirements.txt` for Python dependencies and `docs/` for data and run notes.
