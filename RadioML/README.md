# RadioML: CNN Modulation Classification and Failure Analysis

Back to the [top-level README](../README.md). Portfolio page: https://jkhlim125.github.io/project-lut.html

Modulation classification on RadioML 2016.10a (11 classes, IQ samples of shape `[B, 2, 128]`, SNR from -20 to +18 dB) with 1-D convolutional networks. I trained three models and analysed where each one fails by class and by signal-to-noise ratio (SNR). The same task is used for the LUT network in [`RadioML-LUT/`](../RadioML-LUT).

This folder holds my own scripts, result files and figures. Each model has one result file, so seed-to-seed variation was not measured.

## 1. Models

| Model | Input | Test accuracy |
|---|---|---|
| Baseline 1-D CNN | raw IQ | 60.36% |
| IF-feature CNN | raw IQ plus instantaneous frequency (IF) | 60.17% |
| Two-branch V3 | IQ and IF in separate branches | 61.90% |

![Baseline accuracy by class and SNR](figures/analysis_heatmaps.png)

Accuracy depends strongly on SNR. For the baseline, the mean over the 11 classes is 8.9% to 12.5% from -20 to -14 dB (chance is 9.1%), 51.3% at -6 dB, and between 89.8% and 91.1% from +6 to +18 dB (computed from `results/results_comparison.csv`).

## 2. Failure analysis of the baseline

The numbers below come from `results/summary_baseline.txt` and `results/results_comparison.csv`.

**Confidence:** correct predictions have a mean confidence of 0.83 and a mean top-1 minus top-2 margin of 0.74. Incorrect predictions have 0.42 and 0.23.

**AM-SSB:** other classes are often predicted as AM-SSB. Of all AM-SSB predictions, 1,654 are correct and 4,222 are other classes (71.9%). The share of AM-SSB predictions that are wrong is 90.8% at -20 dB and 88.9% at -14 dB, and is 11.6% or lower from -4 dB up.

**WBFM:** accuracy is 28.1% overall, 40.6% at 10 dB and above, and 3.67% at -10 dB and below. Of the WBFM samples that are misclassified, 915 (63.6%) are predicted as AM-DSB and 396 (27.5%) as AM-SSB.

![IF-feature accuracy by class and SNR](figures/analysis_heatmap_ifreq.png)
![Two-branch V3 accuracy by class and SNR](figures/analysis_heatmap_branch_v3.png)

The IF-feature model scores 25.2% on WBFM and V3 scores 29.6%, so neither extra input fixes that class. V3 accuracies for the other ten classes are between 55.4% and 93.5% (`results/summary_branch_v3.txt`). In V3, 60.3% of the misclassified WBFM samples go to AM-DSB.

The summary file `summary_baseline.txt` labels the WBFM errors "uncertainty-driven" in one place and "confident misclassification" in another, so I do not draw a conclusion about confidence from it.

## 3. Relation to the LUT work

In the LUT network of [`RadioML-LUT/`](../RadioML-LUT), AM-SSB accuracy falls to 5.8% and 68.3% of its samples are predicted as WBFM. AM-SSB and WBFM are the same two classes that stand out here. I have not tested why.

## 4. Code

```
models/     baseline_cnn.py, ifreq.py, branch_v3.py
data/       radio_dataloader*.py           IQ, IF and two-branch variants
training/   train_cnn*.py                  baseline, ifreq, branch_v3
analysis/   analyze_model_detailed.py, analyze_ifreq.py, analyze_branch_v3.py
            analyze_confidence_and_failure.py   confidence, AM-SSB and WBFM analysis
```

## 5. Result files

| File | Contents |
|---|---|
| `results/results_comparison.csv` | Per-class and per-SNR accuracy, AM-SSB and WBFM statistics for the baseline. |
| `results/summary_baseline.txt` | Baseline confidence, WBFM and AM-SSB analysis. |
| `results/summary_branch_v3.txt` | V3 class accuracy and WBFM confusion. |
| `results/summary_ifreq.txt` | IF-feature model summary. |

## Limits

- Each model has one result, so differences of about one point between models (60.36%, 60.17%, 61.90%) may not be reproducible.
- The failure analysis describes these three models on this dataset only. I did not test why WBFM stays low.
