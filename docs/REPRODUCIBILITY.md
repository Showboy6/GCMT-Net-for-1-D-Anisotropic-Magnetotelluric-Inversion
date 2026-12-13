# Reproducing the GCMT-Net experiments

Run notebooks from the repository root in the environment described in [README.md](../README.md). The reference runs used Python 3.10.13, NumPy 1.26.3, PyTorch 2.1.2, CUDA 11.8 and an NVIDIA GeForce RTX 4090 Laptop GPU. CPU inference is supported. Floating-point results may vary across devices and software versions.

## Check the supplied weights

Run **05_Test_Experience.ipynb** with `RUN = None`. It loads `new003.pth` and `data/normalization.json`. These belong to the mixed training run with seed 42 and its lowest validation MSE at epoch 284. The default evaluation uses the 102,400 held-out profiles, in batches of 1,024.

The network sees one sequence of 64 frequencies per station. Invert the output scaling and exponentiate before calculating errors. Each RMSE, MAE and MAPE is computed over 64 depths for one station and one principal direction. The table aggregates these per-profile errors. RMSE and MAE are in Ω m.

| Profiles | Component | Mean RMSE | Median RMSE | Mean MAE | Mean MAPE (%) |
| --- | --- | ---: | ---: | ---: | ---: |
| Smooth | ρxx | 19.257495 | 14.843121 | 14.150114 | 3.626794 |
| Smooth | ρyy | 19.919386 | 15.497595 | 14.748658 | 4.116410 |
| Layered | ρxx | 11.111303 | 4.075368 | 6.547618 | 2.181895 |
| Layered | ρyy | 10.896970 | 4.103058 | 6.463178 | 2.454089 |

These values describe one checkpoint. The paper combines three independent training runs where indicated. The selected example line (ID 6855) affects the section plots only.

## Relative noise experiment

Set `RUN_NOISE = True` in 05 and rerun all cells. For each raw response value x, compute x(1 + pZ), where Z is an independent standard normal deviate and p is 0, 0.03, 0.05 or 0.10. The noise sequence is fixed by field pair, representation and noise level. Apply a floor of 1e-12 before taking natural logarithms. Apply training ranges and clip the normalized inputs to [0, 1] for all four noise levels, including the 0% control. The standard clean comparison above uses unclipped inputs.

Fig. 15 pools squared errors over both components, all depths and all stations before taking the square root. The reference values are in Ω m.

| Profiles | 0% | 3% | 5% | 10% |
| --- | ---: | ---: | ---: | ---: |
| Smooth | 26.0026 | 56.3587 | 84.8300 | 142.3523 |
| Layered | 20.5706 | 75.3217 | 106.9270 | 167.2268 |

## Train a model

1. Run **04_GCMT_Net_train.ipynb** with `QUICK_CHECK = True` for two updates on 128 training rows and a check on 128 validation rows. The output directory ends in `_check`. These weights are for testing the training workflow only.
2. Set `QUICK_CHECK = False` to use all 409,600 training rows and 102,400 validation rows. Choose `CONDITION` from `curve`, `layered`, and `mixed`. For the three independent runs of each condition, use `SEED` values 42, 43 and 44 in separate runs.
3. To evaluate a trained model, set `RUN = Path("runs/mixed_seed42")` in 05 or point it to the appropriate run directory. Each run has its own `best.pth` and `normalization.json`.

Fit the min–max ranges on log-transformed training values only. Channels 0 and 2 share one range and channels 1 and 3 share another. Both target components share a single log-resistivity range. The encoder has three layers, eight heads, a width of 192 and dropout 0.03. Training uses MSE, batch size 64 and AdamW with learning rate 0.0003 and weight decay 0.00001. The first 100 epochs use StepLR with a 50-epoch interval and factor 0.9. The remaining 200 epochs use cosine annealing to 0.00001. Keep the checkpoint with the lowest normalized validation MSE.

## Small generation example

Run **01**, **02** and **03** in sequence. With the default seed 20261107, notebook 01 generates a pool of 128 Gaussian random fields. Notebook 02 selects the first accepted pair after structure-preserving layered parameterization with a 50 Ω m merging threshold. Notebook 03 computes the 1-D forward responses at each station independently. The outputs under `demo/` correspond to the zero-based slice `[256000:256064]` of each released X and Y array.

The example illustrates the generation procedure for one survey line. For full training and evaluation, use the [released arrays and fixed selections](DATASET.md).
