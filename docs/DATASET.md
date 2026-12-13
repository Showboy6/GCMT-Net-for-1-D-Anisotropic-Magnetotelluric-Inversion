# GCMT-Net synthetic data and model weights

Extract `data/Synthetic_Samples.rar` into `data/` with a RAR-compatible utility. The four arrays occupy about 2.93 GiB. All paths in the following table are relative to `data/`.

| File | Contents |
| --- | --- |
| `curve/X_all.npy`, `layered/X_all.npy` | Each contains 512,000 responses of shape (4, 64), float64 |
| `curve/Y_all.npy`, `layered/Y_all.npy` | Each contains 512,000 resistivity profiles of shape (2, 64), float64 |
| `curve/indices.npz`, `layered/indices.npz`, `mixed/indices.npz` | Fixed selections and splits for the three training conditions |
| `normalization.json` | Training ranges for the supplied mixed-training checkpoint |

The two representations share the same underlying 8,000 pairs of 2-D resistivity fields. Each pair contributes 64 stations. The archive contains synthetic data only. The Dachaidan field data cannot be redistributed.

## Array conventions

Each row of X contains apparent resistivity (Ω m) and phase (degrees) for xy, followed by the corresponding values for yx. The 64 frequencies are logarithmically spaced from 0.01 to 10,000 Hz. The two rows of each target are the principal resistivities ρxx and ρyy (Ω m) at 64 depths. The bottom layer extends to a half-space. Notebook 03 specifies the depth grid.

## Selections and splits

The split keeps all 64 stations and both representations of a field pair together. Each representation has 409,600 training candidates, 51,200 validation profiles and 51,200 test profiles. Only the training selection varies across conditions.

| Training condition | Smooth training | Layered training | Common validation | Common test |
| --- | ---: | ---: | ---: | ---: |
| curve | 409,600 | 0 | 102,400 | 102,400 |
| layered | 0 | 409,600 | 102,400 | 102,400 |
| mixed | 204,800 | 204,800 | 102,400 | 102,400 |

For mixed training, each of the 6,400 training pairs supplies 32 smooth columns and the 32 complementary layered columns. The validation and test sets each contain both representations of all 64 stations from 800 separate pairs.

Each index file describes 614,400 selected entries. The split indices address `sample_ids`, which in turn address the source arrays. For example, the following code selects the smooth test rows.

```python
import numpy as np

with np.load("data/mixed/indices.npz", allow_pickle=False) as split:
    ids = split["sample_ids"][split["test_idx"]]
kind, row = np.divmod(ids, 512_000)
smooth_test_rows = row[kind == 0]
assert len(smooth_test_rows) == 51_200
```

Kind 0 denotes smooth profiles and kind 1 denotes layered profiles. Within either array, `row // 64` identifies the field pair and `row % 64` identifies its station, both zero-based.

## Released files

| File | Bytes | SHA-256 |
| --- | ---: | --- |
| `data/Synthetic_Samples.rar` | 1,545,610,680 | `9fa8844fb95866f47530102905e878e8df6b6c9dac9079559bd7848369891f68` |
| `new003.pth` | 9,347,328 | `592b23557b4ef8ec45e474d5c87688c1955a90353b274b9bb898f70306e6c705` |

On Windows, use `Get-FileHash -Algorithm SHA256 .\new003.pth, .\data\Synthetic_Samples.rar` to check the files. A file of about 130 bytes is a Git LFS pointer.
