# LutNet: Pruning Fix and Hardware Trade-off on CIFAR-10

Back to the [top-level README](../README.md). Portfolio page: https://jkhlim125.github.io/project-lut.html

Analysis and a pruning-count fix for a LUT-based neural network trained on CIFAR-10. The network is built from FPGA lookup tables, so its hardware cost depends on how many inputs each table keeps (input pins) and how many FPGA slices the tables occupy after packing, not on the parameter count alone.

The LUT framework was developed by Prof. Wei Zhang's group at HKUST and published as FPGN (Liang et al., 2026; [paper](https://arxiv.org/abs/2607.08427), [code](https://github.com/MasLiang/FPGN)). My UROP1100 work used this framework. This folder does not include it; it holds my analysis scripts, result files and figures.

## 1. The pruning-count fix

Global sensitivity pruning removes the weights whose sensitivity falls below a threshold taken from the requested sparsity. Several weights can have exactly the threshold value (a tie), and the original selection did not decide among them, so the number of pruned weights came out short of the request.

![Naive vs tie-aware pruning](figures/pruning_logic.png)

The fix selects the remaining weights from the tie group until the requested count is reached. `results/threshold_check_summary.txt` records one tensor:

| Quantity | Value |
|---|---|
| Tensor elements | 1,152 |
| Sparsity target | 0.60 |
| Threshold | 0.18 |
| Target prune count | 691 |
| Prune count before the fix | 682 (28 values tied at the threshold) |
| Prune count after the fix | 691 |

This is one tensor. The scripts that produce the table are in `analysis_code/check_pruning_consistency.py`.

## 2. Training phases

The training logs show four phases: warmup, pairing, pruning surgery and recovery. `analysis_code/parse_train_log.py` extracts the accuracy and loss per epoch and the phase events from the raw logs.

![Training phases](figures/training_phase_transition.png)

Three of the four logs summarised in `results/lutnet_summary_metrics.csv` hold several runs back to back; the summary uses the last run in each file. In those runs the best test accuracy over all epochs is 77.06% to 79.66% (best epoch 39 to 77), and the accuracy at the last epoch is 51.30% to 59.74%. Every best epoch comes before pruning surgery at epoch 80, so the best accuracy belongs to the network before pruning, not to the final pruned network.

## 3. Accuracy against estimated hardware saving

The sweep varied the pruning sparsity and the pack ratio, the setting that controls how many table pairs are packed. It has 40 logged runs, 38 of them with accuracy recorded, and one seed. Each run reports the accuracy and an estimated pin and slice reduction. The estimates come from the packing count in the training script, not from FPGA synthesis.

![Maximum accuracy against pin reduction](figures/fig2_pareto_max_acc_vs_pin_reduction.png)

In the figure, runs with packing (green) keep more accuracy than runs with pruning alone (blue, pack ratio 0) over the range of pin reduction where both exist, about 45% to 90%.

![Accuracy drop against pin reduction](figures/fig4_accuracy_drop_vs_pin_reduction.png)
![Best run per pack ratio](figures/fig5_best_per_pack_ratio.png)

`results/log_comparison_table.csv` lists four further logs, separate from the sweep and trained for about 300 epochs, which is why their accuracies sit higher than the sweep's. Each row is the last run in its log file; the last run in log1x_l1 stops at epoch 290, so its last-epoch value is from epoch 289. Reductions are estimates; accuracies are the best epoch and the last epoch of that run.

| Log | Pack ratio | Sparsity | Best accuracy | Last-epoch accuracy | Estimated pin reduction | Estimated slice reduction |
|---|---|---|---|---|---|---|
| log1x_l1 | 0.9 | 0.6 | 77.06% | 56.39% | 68.54% | 61.16% |
| log1x_l2 | 0.8 | 0.8 | 78.27% | 52.15% | 74.22% | 55.89% |
| log2x_l1 | 0.5 | 0.9 | 78.11% | 59.74% | 85.89% | 81.11% |
| log2x_l2 | 0.5 | 0.9 | 79.66% | 51.30% | 84.16% | 70.71% |

## 4. Analysis code

| Script | Purpose |
|---|---|
| `analysis_code/check_pruning_consistency.py` | Detects threshold ties and compares the target, original and fixed prune counts. |
| `analysis_code/compare_packratio_runs.py` | Compares runs across pack ratios and builds the comparison tables. |
| `analysis_code/parse_train_log.py` | Parses accuracy, loss and pruning events from raw training logs. |
| `analysis_code/l1_paper_figures.py` | Draws the Pareto and trade-off figures. |

## 5. Result files

| File | Contents |
|---|---|
| `results/threshold_check_summary.txt` | Tie statistics and prune-count errors for the fix. |
| `results/log_comparison_table.csv` | Accuracy and estimated slice and pin reduction for four logs. |
| `results/lutnet_summary_metrics.csv` | Best and final accuracy and phase flags for the same four logs. |

## Limits

- Pin and slice reductions are estimates from the pruned structure. No FPGA synthesis or board measurement was run.
- One seed per setting, so small differences between settings may not be reproducible.
- Best accuracy is taken over epochs on the test set, and it is higher than the last-epoch accuracy in every log above.
- The fix is checked on one tensor.
