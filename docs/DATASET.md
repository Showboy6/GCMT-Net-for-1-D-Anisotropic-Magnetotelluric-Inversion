# Dataset and Artifact Contract

## Local Artifacts

| File | Purpose | Shape / format | Size |
| --- | --- | --- | ---: |
| `X_all.npy` | MT response inputs, not uploaded by default | `(512000, 4, 64)`, `float64` | 1000 MiB |
| `Y_all.npy` | Anisotropic resistivity targets, not uploaded by default | `(512000, 2, 64)`, `float64` | 500 MiB |
| `new003.pth` | PCMT-Net state dictionary | PyTorch checkpoint | 8.9 MiB |
| `样本数据.rar` | Compressed sample-data archive | RAR archive | 648 MiB |
| `MT1D_Forward.py` | 1-D anisotropic MT forward solver | Python module | source |

The NumPy arrays together hold 512,000 paired samples. They must be generated or
obtained separately before training or evaluation. The evaluation notebook groups
them as 8,000 groups of 64 samples; this grouping is part of the current
evaluation code and is not a stored train/test split.

## Tensor Semantics

`X_all.npy` is a three-dimensional response tensor. The existing repository
description identifies its four channels as apparent resistivity and phase in the
`xy` and `yx` polarization modes. The training notebook groups channels 0 and 2
as apparent-resistivity channels and channels 1 and 3 as phase channels.

`Y_all.npy` is a two-channel resistivity tensor. The existing repository
description identifies the two channels as the resistivity distributions in the
X and Y directions. Both inputs and targets use 64 sequence positions.

## Preprocessing Used by the Notebooks

The training notebook applies `log` followed by Min-Max normalization:

- `X_all.npy`: one Min-Max range shared by channels 0 and 2, and another shared
  by channels 1 and 3.
- `Y_all.npy`: one global Min-Max range across both target channels.
- Both tensors are transposed from `(N, C, L)` to `(N, L, C)` before entering the
  Transformer.

The evaluation notebook currently computes a single global Min-Max range for all
four input channels. This is different from the training notebook. Do not use the
reported evaluation values as a training-equivalent benchmark until the same
input transform is used by both stages.

## Storage and Git LFS

The full local artifact set is approximately 2.16 GiB. Binary arrays, checkpoints,
and archives must not be committed as ordinary Git blobs. The root
`.gitattributes` configures Git LFS for `.npy`, `.pth`, and `.rar` files.

When cloning an LFS-enabled repository, retrieve the binary objects explicitly:

```powershell
git lfs pull
```

Before training or evaluation, verify that the arrays are actual NumPy files and
not small Git LFS pointer text files.
