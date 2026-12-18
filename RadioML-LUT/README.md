# RadioML-LUT: LUT Workflow on RadioML Signals

Back to the [top-level README](../README.md). Portfolio page: https://jkhlim125.github.io/project-lut.html

This folder adapts the LUT pruning and packing workflow from [`LutNet/`](../LutNet) (CIFAR-10 images) to RadioML, a dataset of short radio recordings labelled by modulation type. [`RadioML/`](../RadioML) holds the conventional CNN results on the same task.

The LUT framework was developed by Prof. Wei Zhang's group at HKUST and published as FPGN (Liang et al., 2026; [paper](https://arxiv.org/abs/2607.08427), [code](https://github.com/MasLiang/FPGN)). My UROP1100 work used this framework. This folder does not include it; it holds my result files and figures.

## What I changed

LUT operators expect binary-compatible inputs, and RadioML samples are 1-D IQ signals rather than image patches. The adaptation has four parts:

- Bitplane preprocessing: each IQ channel is clamped, scaled to unsigned 8-bit and unpacked into bitplanes, and each I and Q bitplane group is quantized separately (`LUTQuant1d`).
- `LUTConv1d`: the patch-extraction front end is reworked for 1-D signals, and the kernel and its sensitivity, mask and pruning interfaces are kept.
- A six-stage residual LUT backbone with a dense classifier head.
- Separate hardening of the convolution LUTs and the activations: binary activations are switched on only after every convolution layer has hardened.

The schedule of the pruning-first run (`pruning_pack_staged`), from the phases recorded in its log: pairing at epoch 6, the BIB regularization loss from epoch 6 to 79, pruning at epoch 80, recovery until epoch 100, and activation hardening from epoch 170. Each run lasts 200 epochs.

## Result

Two runs used the same hardening flow. The pruning-first run includes the pairing, regularization, pruning and recovery steps; the no-prune control leaves them out.

| Run | Final test accuracy | Behaviour |
|---|---|---|
| Pruning-first (`pruning_pack_staged`) | 40% | Between 54% and 61% from epoch 6 to 169, then between 39% and 49% |
| No-prune control (`staged_no_prune`) | 29% | Between 57% and 61% from epoch 6 to 169, then falls from 49% to between 26% and 31% by the last epochs |

Both runs reach about 61% as their best epoch (epoch 29 for pruning-first, epoch 37 for the control), read from the logged curves, which are stored at whole-percent resolution. The curves separate after activation hardening starts. This is one pair of runs, one seed each, so it does not show that pruning helps in general. The logs label this metric as validation, but the parser copies it into both the validation and test arrays. The historical code version is unavailable, so which split the curves come from is unconfirmed; final test results were recorded separately.

![Pruning-first run](figures/epoch_compare_pruning_pack_staged.png)
![No-prune control](figures/epoch_compare_staged_no_prune.png)

Hardware estimate for the pruned network (`results/pruning_packing_summary.csv`): 36,916 of 96,768 LUT inputs are pruned (38.1%), and mask sparsity rises with depth from 0.23 in the first layer to 0.42 in the last. The estimated slice count after packing is 11,150 against 16,128 LUTs before, a reduction of about 31% if each LUT is counted as one slice before packing. These are estimates from the pruned topology, not FPGA synthesis.

## Where the fully hardened network fails

The pruned, fully hardened network has an overall test accuracy of 40.3% (`results/class_accuracy.txt`, 22,000 test samples, 2,000 per class). Per class:

**AM-SSB:** 5.8% correct, and 68.3% of its samples are predicted as WBFM.

**QAM16:** 16.4% correct, and 31.2% of its samples are predicted as QAM64.

**WBFM:** 56.5% correct.

Row-normalised confusion is in `results/confusion_matrix_normalized.csv`.

![Confusion matrix of the pruned, fully hardened LUT network](figures/confusion_lut_pruned.png)

The same two classes stand out in the conventional CNN of [`RadioML/`](../RadioML): other classes are often predicted as AM-SSB, and WBFM accuracy never exceeds 50% at any SNR. I have not tested why they are also involved in the largest errors of the LUT network.

## Limits

- One pair of runs at a single sparsity and pack-ratio setting; no sweep over either.
- Accuracy falls fastest when activation hardening starts at epoch 170 and does not recover in either run.
- Packing numbers are estimates. Physical plan generation, netlist export and FPGA synthesis were not done.

## Files

```
figures/
  epoch_compare_pruning_pack_staged.png   pruning-first curves
  epoch_compare_staged_no_prune.png       no-prune control curves
  confusion_lut_pruned.png                row-normalised confusion matrix
results/
  class_accuracy.txt                      per-class accuracy
  confusion_matrix_normalized.csv         11x11 row-normalised confusion
  pruning_packing_summary.csv             per-layer sparsity and estimated packing
```
