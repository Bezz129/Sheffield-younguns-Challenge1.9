# Part B: specimen and lattice parameter (diffraction)

*Nathan Berry*

The task: for each of 32 simulated electron diffraction patterns, identify the specimen (Au, Si or SrTiO₃) and measure
its lattice parameter a.

[`Part_B_Notebook.ipynb`](Part_B_Notebook.ipynb) covers:
1. looking at the diffraction patterns;
2. the **spot fit**: find the pattern centre and the spots, convert their distances to |g|, index them for each candidate
   crystal and fit a, keeping the candidate that explains the most spots;
3. results on the 32 challenge patterns;
4. **tests against simulated ground truth** (room temperature, thermal expansion, camera-length miscalibration),
   including why mistakes lean towards SrTiO₃ and when silicon can look like SrTiO₃;
5. an improvement: **checking each answer against simulated templates** of every specimen at the same camera length,
   which identifies all simulated test patterns correctly;
6. the final answers, written to [`predictions_partB.csv`](predictions_partB.csv) (the same columns as the
   submission, with the Part A columns blank). `../Part_A/predict_part_a.py` merges them with the Part A answers
   into the team's `../predictions.csv`.

The notebook runs from this folder, with TEM-view and the hackathon kit cloned next to the repository (see the main
README).
