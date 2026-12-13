# GCMT-Net for 1-D anisotropic magnetotelluric inversion

**1-D anisotropic magnetotelluric inversion based on geostatistically consistent data**

GCMT-Net is a Transformer-based network for 1-D magnetotelluric inversion in media with principal-axis anisotropy. The proposed data generation framework integrates geostatistical consistency and structure-preserving layered parameterization to generate smooth and layered training samples. GCMT-Net independently recovers the two principal resistivity profiles at each station from apparent resistivity and phase responses.

## Dataset overview

| Dataset | Training | Validation | Testing | Total |
| --- | ---: | ---: | ---: | ---: |
| Smooth | 409,600 | 51,200 | 51,200 | 512,000 |
| Layered | 409,600 | 51,200 | 51,200 | 512,000 |

Each training run uses 409,600 samples. The mixed training set contains 204,800 smooth and 204,800 layered samples. All three training configurations share the same validation and test sets, each with 102,400 samples.

## Pretrained model and dataset

| Download | Description | Size |
| --- | --- | ---: |
| [new003.pth](https://media.githubusercontent.com/media/Showboy6/GCMT-Net-for-1-D-Anisotropic-Magnetotelluric-Inversion/main/new003.pth) | Pretrained GCMT-Net weights | 8.91 MiB |
| [Synthetic_Samples.rar](https://media.githubusercontent.com/media/Showboy6/GCMT-Net-for-1-D-Anisotropic-Magnetotelluric-Inversion/main/data/Synthetic_Samples.rar) | Synthetic datasets, split indices and normalization parameters | 1.44 GiB |

Save `new003.pth` in the repository root and `Synthetic_Samples.rar` in `data/`. GitHub's **Download ZIP** may contain Git LFS pointers for these files. If so, replace them using the download links above.

## Evaluate the released model

1. Download the repository and the two files above. If you cloned the repository with Git, install [Git LFS](https://git-lfs.com/) and run `git lfs pull` in the repository root to fetch both files.
2. Extract `data/Synthetic_Samples.rar` directly into `data/`. Check that `data/normalization.json` and `data/curve/X_all.npy` exist.
3. From the repository root, create the environment once and start JupyterLab.

```powershell
conda env create -f environment.yml
conda activate PytorchGPU
jupyter lab
```

4. Open [05_Test_Experience.ipynb](05_Test_Experience.ipynb), select the PytorchGPU environment, and run all cells. It loads the supplied mixed-training weights (seed 42, epoch 284) and tests 51,200 smooth and 51,200 layered profiles. No training is required. Set `RUN_NOISE = True` to include the noise experiment.

## Notebooks

| Notebook | Purpose |
| --- | --- |
| [01 · Generate samples](01_Generation_and_pairing_of_GRF_samples.ipynb) | Pair 2-D Gaussian random fields with an absolute Pearson correlation above 0.8 and extract 64 station profiles per pair. |
| [02 · Parameterize layers](02_Structure-Preserving_Layered_Parameterization.ipynb) | Convert smooth profiles to layered models using a 50 Ω·m merging threshold. |
| [03 · Compute MT responses](03_Parallel%20Frequency-wise%20Forward%20Computation.ipynb) | Compute independent 1-D MT responses at 64 frequencies per station using [MT1D_Forward.py](MT1D_Forward.py). |
| [04 · Train GCMT-Net](04_GCMT_Net_train.ipynb) | Train on smooth, layered or mixed samples and save the checkpoint with the lowest validation MSE. |
| [05 · Evaluate GCMT-Net](05_Test_Experience.ipynb) | Measure resistivity errors on held-out profiles, plot survey-line sections and optionally test noise sensitivity. |

Run **01 → 02 → 03** for a small example in `demo/`. **04** and **05** read the published arrays in `data/` independently. Notebook 04 defaults to a quick training check. Set `QUICK_CHECK = False` for the 300-epoch schedule.

See [Data and splits](docs/DATASET.md) and [Reproducing the experiments](docs/REPRODUCIBILITY.md) for file checksums, configuration and reference results.
