# Submission: `predictions.csv`

One row per challenge case (92), with the columns the organisers' scorer expects:
`case, defocus_nm, astigmatism_nm, astigmatism_deg, specimen, a_A`.

| Rows | Part | Status |
|---|---|---|
| `ctf-000` … `ctf-059` (60) | A | filled in: `defocus_nm`, `astigmatism_nm`, `astigmatism_deg` |
| `diff-000` … `diff-031` (32) | B | **to fill in**: `specimen` (`au`, `si` or `sto`) and `a_A` (lattice parameter, Å) |

## Part B: adding your predictions
Fill in `specimen` and `a_A` on the `diff-…` rows of this file and leave the CTF columns empty on those rows.
Re-running `predict_part_a.py` keeps whatever is in `specimen` and `a_A`, so the two parts cannot overwrite each other.

## Part A: how these were made
`python predict_part_a.py` (add `--test` to score the model on our 200-image test set first). The CNN alone, a
ResNet-18 trained on the HPC with `HPC/train_ctf_cnn.py --arch resnet18 --input full`; `part_a_info.json`
records the exact model file (SHA-256). The model (61 MB) is on the shared Drive in `Part A/HPC/`, not in git.

On our 200-image test set it scores 99.4 (reference fitter: 88.4), with no case below 50.
