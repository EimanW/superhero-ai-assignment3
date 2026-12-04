# Member 3014 handover

Huzaima (24I-3014) completed Task 3 in [3014_neural_networks.ipynb](3014_neural_networks.ipynb). The executed notebook contains G12–G15, T9–T10 and Q9, Q10 and Q12. Q11, T11 and G16 await Hamza's verified Task 1 exports. The comparison cells and synthetic ranking checks are in the notebook. Codex assisted with implementation, execution and verification.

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

## Complete Q11, T11 and G16

1. Export `results/task1_test_results.csv` from Hamza's final test evaluation. Use the header `model,test_accuracy,test_macro_f1,villain_recall` and exactly one full-precision row for each of `Baseline`, `Decision Tree` and `KNN`.
2. Save `results/task1_test_provenance.json` with the independently recorded `test_sha256`, `test_row_count`, `test_class_support` and `target_encoding` from Task 1. The expected values are one of the two test digests above, `225`, `{"0": 137, "1": 88}` and `{"0": "Hero", "1": "Villain"}`. Include a full `source_commit` or a traceable `provenance_reference`.
3. Start a fresh notebook kernel and run the four code cells tagged `task3-final-comparison` in order, starting at **Final model comparison**. They read the two tasks' saved results, check the test provenance, answer Q11, render T11 and write `figures/G16_final_comparison.png`. Save the updated outputs. This section runs independently of the network training and test-evaluation cells.

The ranking chooses among models within strictly less than 0.01 of the highest remaining test Macro-F1 at each rank. It prefers higher Villain recall, then higher Macro-F1, then the fixed order Baseline, Decision Tree, KNN, Network A, Network B. This resolves overlapping near ties. A model beats the baseline only with strictly higher Macro-F1.

## Integrate into the team notebook

1. Keep the order **Data Preparation → Task 1 → Task 2 → Task 3 → Final ranking**.
2. Move Task 3's imports, data, fit, evaluation and reporting cells into the Task 3 section. Place Q12 with the Task 3 answers.
3. Move the cells tagged `task3-final-comparison` together into the final ranking section. They contain Q11 and verify that both tasks used the same official test rows. Keep paths relative to the clone root.
4. Carry over G12–G15 and the saved Task 3 exports. Check the numbering, figures and outputs after integration.

## Figure and result files

- [G12 editable diagrams.net layout](figures/G12_network_architectures.drawio) and [G12 rendered PNG](figures/G12_network_architectures.png).
- [G13 Network A loss](figures/G13_network_a_loss.png), [G14 Network B loss](figures/G14_network_b_loss.png) and [G15 test confusion matrices](figures/G15_network_confusion_matrices.png).
- [Full-precision Task 3 test results](results/task3_test_results.csv), [test provenance](results/task3_test_provenance.json) and [epoch histories](results/task3_training_history.csv).
