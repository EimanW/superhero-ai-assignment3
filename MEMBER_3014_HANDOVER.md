# Member 3014 handover

**Run recorded here:** the standalone Task 3 run at commit `05443ca`. The final team run is in `superhero_project.ipynb` and `superhero_report.html`. The shared Task 3 exports and plots reflect the team run. Network B scored 0.497781 macro-F1 in that run, and KNN ranked first on the Villain-recall tie-break.

Huzaima (24I-3014) completed Task 3 in [3014_neural_networks.ipynb](3014_neural_networks.ipynb). The executed notebook contains G12–G16, T9–T11 and Q9–Q12. The final comparison uses Hamza's verified Task 1 exports and the saved Task 3 scores. Codex assisted with implementation, execution and verification.

## Repository and data

- The repository is `EimanW/superhero-ai-assignment3`. Run from the clone root.
- The branch is `feat/neural-networks-24i-3014`, created from `origin/main` at `e0b3bf7f0c0e5804b666e23e40823e8861ed5f62`.
- The [Clean Set B training CSV](data/clean/clean_set_B_train.csv) SHA-256 is `8e7d473ba8844c4f69e23e5bfffaab28cc7c0cf89538be831bbe3c2cc985dc6e`.
- The [Clean Set B test CSV](data/clean/clean_set_B_test.csv) SHA-256 for this run is `c451234a6df68a212d9205afb4aad96ef57f0411983752a774b7f2f4cd2de28a` (Windows CRLF). The tracked LF form of the same data has SHA-256 `799bf216120b780474f17df4a9ee883a92a7839be4fb6f6983ce68fd99ad320b`.
- The target maps Good to Hero (0) and Bad to Villain (1). The models use only the six ability scores. The official test CSV was first read after both networks finished and restored their best weights.

| Split | Rows | Hero (0) | Villain (1) |
| --- | ---: | ---: | ---: |
| Clean Set B training | 916 | 588 | 328 |
| Fit | 732 | 470 | 262 |
| Validation | 184 | 118 | 66 |
| Official test | 225 | 137 | 88 |

## Results

Both networks used Adam at 0.001, binary cross-entropy, seed 42, batch size 32, up to 200 epochs, patience 15 on validation loss and a 0.5 decision threshold.

| Network | Architecture and parameters | Epochs executed | Best epoch | Minimum validation loss |
| --- | --- | ---: | ---: | ---: |
| A | 6 → 8 ReLU → 1 sigmoid, 65 | 163 | 148 | 0.620991 |
| B | 6 → 16 ReLU → 8 ReLU → 1 sigmoid, 257 | 87 | 72 | 0.631627 |

| Network | Split | Accuracy | Macro-F1 | Log loss |
| --- | --- | ---: | ---: | ---: |
| A | Train (fit) | 0.649 | 0.490 | — |
| A | Validation | 0.636 | 0.460 | 0.621 |
| A | Test | 0.609 | 0.442 | 0.681 |
| B | Train (fit) | 0.663 | 0.500 | — |
| B | Validation | 0.630 | 0.447 | 0.632 |
| B | Test | 0.604 | 0.461 | 0.681 |

Network B improved test Macro-F1 by 0.019054. Its test Villain recall was 0.114 (10 of 88), compared with Network A's 0.080 (7 of 88). Both showed slight post-best loss divergence. The train–test Macro-F1 gaps were 0.047356 for A and 0.039207 for B.

## Reproduce the notebook

The recorded run used CPU TensorFlow 2.21.0 and Keras 3.16.0 with Python 3.13.15. The provenance file records all reported versions. The workspace already contains the repo-local `.venv`. On another machine, create a Python 3.13 environment and install the recorded versions. With uv in Windows PowerShell, run from the repository root.

```powershell
uv venv --python 3.13 .venv
uv pip install --python .venv/Scripts/python.exe tensorflow==2.21.0 keras==3.16.0 `
  pandas==3.1.2 numpy==2.5.5 scikit-learn==1.9.1 matplotlib==3.11.2 seaborn==0.13.2 `
  jupyter==1.1.1 ipykernel==7.4.0 nbformat==5.11.1 nbclient==0.11.0
```

In VS Code, open the notebook, select `.venv/Scripts/python.exe`, restart the kernel and run all cells. For command-line execution from a fresh kernel, run the following in PowerShell. The original execution used nbclient and two TensorFlow intra-op and inter-op threads.

```powershell
$env:JUPYTER_PATH = Join-Path (Get-Location) '.venv/share/jupyter'
$env:TF_NUM_INTRAOP_THREADS = '2'
$env:TF_NUM_INTEROP_THREADS = '2'
.\.venv\Scripts\python.exe -m nbconvert --to notebook --execute --inplace `
  --ExecutePreprocessor.timeout=1200 3014_neural_networks.ipynb
```

## Final comparison

The Task 1 exports are byte-for-byte copies from `0d1efaff55d7dcf1a8cceecd81b6fa5cc53cf632`, verified on the fetched `origin/main`. Both manifests use `e0b3bf7f0c0e5804b666e23e40823e8861ed5f62` in `source_commit` for the underlying data revision. [Task 1 results](results/task1_test_results.csv) · [Task 1 provenance](results/task1_test_provenance.json) · [Task 3 results](results/task3_test_results.csv) · [Task 3 provenance](results/task3_test_provenance.json)

Both runs recorded the same SHA-256 of the exact cleaned CSV bytes (Windows CRLF) and 225 rows with 137 Heroes and 88 Villains. The tracked holdout blob is identical at both result revisions. Both runs used the shared Clean Set B preparation, including name deduplication, blanks and zero scores treated as missing, the three-missing-score cutoff and Good/Bad filtering. The model notebooks confirm the same six ability features and Good = Hero (0), Bad = Villain (1). Each run fitted its preprocessing on its training data and used the cleaned official holdout for final scoring after model selection or early stopping. Accuracy is the fraction correct, Macro-F1 averages the two class F1 scores, and Villain recall is the fraction of actual Villains correctly predicted.

### T11 · Final ranking

| Rank | Model | Test accuracy | Test Macro-F1 | Villain recall | Beats baseline? |
| ---: | --- | ---: | ---: | ---: | --- |
| 1 | KNN | 0.5955555555555555 | 0.5008654103995515 | 0.20454545454545456 | yes |
| 2 | Network B | 0.6044444444444445 | 0.4612445855417149 | 0.11363636363636363 | yes |
| 3 | Network A | 0.6088888888888889 | 0.4421906693711968 | 0.07954545454545454 | yes |
| 4 | Decision Tree | 0.56 | 0.4080363549390098 | 0.06818181818181818 | yes |
| 5 | Baseline | 0.6088888888888889 | 0.3784530386740331 | 0.0 | no |

KNN ranks first with the highest test Macro-F1. At each rank, the notebook considers models strictly less than 0.01 from the highest remaining Macro-F1 and prefers higher Villain recall, then higher Macro-F1, then the fixed order Baseline, Decision Tree, KNN, Network A, Network B. This defines how overlapping near ties would be handled. The smallest gap in these results was 0.0190539161705181, so the tie-break was unused. A model beats the baseline only with strictly higher Macro-F1. T11 is embedded at three decimal places, with the full-precision ranking saved in [task3_final_ranking.csv](results/task3_final_ranking.csv).

### G16 and Q11

G16 is embedded and exported with the prescribed model colours, hatching for Macro-F1 and a 0–1 scale. KNN leads on Macro-F1, while the Baseline and Network A share the highest accuracy. [G16 PNG](figures/G16_final_comparison.png)

Q11 is answered in the notebook. Network A and Network B beat Decision Tree by 0.034154 and 0.053208 Macro-F1, respectively. They trail KNN by 0.058675 and 0.039621. Decision Tree and KNN fit on all 916 cleaned training rows. The networks fit on 732 rows (the 80% training portion) and used the other 184 for validation.

### Files and verification

- Updated `3014_neural_networks.ipynb` and this handover. Added the T11 CSV and G16 PNG. The two unchanged Task 1 exports are already tracked on `origin/main`.
- Only the four tagged code cells ran, using the existing IPython environment. The notebook passed schema validation and those cells produced no errors. All five ranked rows match the saved source scores, the baseline flags use the strict Macro-F1 comparison, and all ten G16 bar heights match T11. The exported chart was checked visually.
- The original cells and outputs outside the comparison section, Task 3 result exports and G12–G15 match the existing Task 3 commit. Q9's improvement, Q10's best epochs (148 and 72) and loss divergence, and Q12's feature and class-imbalance limitations remain consistent. Model training and tuning were skipped.

## Integrate into the team notebook

1. Keep the order **Data Preparation → Task 1 → Task 2 → Task 3 → Final ranking**.
2. Move Task 3's imports, data, fit, evaluation and reporting cells into the Task 3 section. Place Q12 with the Task 3 answers.
3. Move the cells tagged `task3-final-comparison` together into the final ranking section. Run the four tagged code cells in order from the repository root to refresh Q11, T11 and G16 from the saved exports.
4. Carry over G12–G16, both tasks’ comparison exports and the ranking CSV. Add Q11 and the final comparison to the report, then verify the merged notebook, report and submission package.

## Figure and result files

- [G12 editable diagrams.net layout](figures/G12_network_architectures.drawio) and [G12 rendered PNG](figures/G12_network_architectures.png).
- [G13 Network A loss](figures/G13_network_a_loss.png), [G14 Network B loss](figures/G14_network_b_loss.png) and [G15 test confusion matrices](figures/G15_network_confusion_matrices.png).
- [Full-precision Task 3 test results](results/task3_test_results.csv), [test provenance](results/task3_test_provenance.json) and [epoch histories](results/task3_training_history.csv).
