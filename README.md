# GCMT-Net for 1-D anisotropic magnetotelluric inversion

**1-D anisotropic magnetotelluric inversion based on geostatistically consistent data**

GCMT-Net uses a Transformer encoder to estimate two principal resistivity profiles from the apparent resistivities and phases at a single station. Paired Gaussian random fields supply spatially correlated training samples. Each station is modeled and inverted independently.

## Evaluate the released model

1. Obtain the repository and the two large files. For a Git checkout, install [Git LFS](https://git-lfs.com/) and run `git lfs pull` in the repository root. GitHub's **Download ZIP** may contain only pointers. In that case, download the actual files from the file pages for [new003.pth](new003.pth) and [样本数据.rar](data/样本数据.rar), or use a Git LFS checkout.
2. Extract `data/样本数据.rar` directly into `data/`. Check that `data/normalization.json` and `data/curve/X_all.npy` exist.
3. From the repository root, create the environment once and start JupyterLab.

```powershell
conda env create -f environment.yml
conda activate PytorchGPU
jupyter lab
```

4. Open **05_Test_Experience.ipynb**, select the PytorchGPU environment, and run all cells. It loads the supplied mixed-training weights (seed 42, epoch 284) and tests 51,200 smooth and 51,200 layered profiles. No training is required. Set `RUN_NOISE = True` to include the noise experiment.

## Notebooks

| Notebook | Purpose |
| --- | --- |
| 01 | Generate and pair 2-D Gaussian random fields |
| 02 | Convert smooth profiles to layered models and select a 64-station example |
| 03 | Compute 1-D responses with `MT1D_Forward.py` |
| 04 | Train GCMT-Net and retain the lowest validation MSE checkpoint |
| 05 | Evaluate physical resistivity errors and display station profiles and sections |

Run **01 → 02 → 03** for a small example in `demo/`. **04** and **05** read the published arrays in `data/` independently. Notebook 04 defaults to a quick training check. Set `QUICK_CHECK = False` for the 300-epoch schedule.

The repository URL, `04_PCMT_Net_train.ipynb`, and `new003.pth` retain their original names for compatibility. PCMT-Net was renamed GCMT-Net.

See [Data and splits](docs/DATASET.md) and [Reproducing the experiments](docs/REPRODUCIBILITY.md) for file checksums, configuration and reference results.
