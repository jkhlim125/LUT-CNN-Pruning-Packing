# LUT-CNN Pruning and Packing

Pruning and packing of LUT-based CNNs on CIFAR-10, extended to RadioML signal classification.

**Portfolio page:** https://jkhlim125.github.io/project-lut.html

Code, results and figures from my UROP1100 project at HKUST (supervisor: Prof. Wei Zhang). The project asks whether FPGA lookup tables (LUTs) can replace multipliers in a neural network, and what shrinking the tables costs in accuracy. It has three parts: a CIFAR-10 pruning and packing study, a conventional CNN on RadioML radio signals, and the LUT workflow adapted to RadioML.

## Credit

The LUT framework was developed by Prof. Wei Zhang's group at HKUST and published as FPGN (Liang et al., 2026): [paper](https://arxiv.org/abs/2607.08427) and [code](https://github.com/MasLiang/FPGN). My UROP1100 work used this framework. This repository does not include the framework. It holds my analysis scripts, result files and figures, and some code is reorganised to show the parts I wrote.

## What I did

- Analysed the framework's training and pruning pipeline.
- Found and fixed a pruning-count bug caused by tied sensitivity values at the pruning threshold.
- Ran pruning and packing sweeps on CIFAR-10 and plotted accuracy against estimated hardware saving.
- Adapted the workflow to RadioML 1-D signals and ran a pruning-first versus no-prune comparison.
- Wrote the failure-analysis scripts for a conventional 1-D CNN on RadioML.

## Parts

| Folder | What it covers | Result |
|---|---|---|
| [LutNet/](LutNet) | Pruning fix and accuracy against estimated hardware saving, CIFAR-10 | One tensor: 682 pruned instead of the 691 requested, 691 after the fix. Sweep: 40 logged runs, 38 with accuracy recorded, one seed. |
| [RadioML/](RadioML) | Conventional 1-D CNN on RadioML and where it fails | Test accuracy 60.36% (baseline) and 61.90% (two-branch model). AM-SSB attracts other classes; WBFM is at 28.1%. |
| [RadioML-LUT/](RadioML-LUT) | LUT workflow adapted to RadioML | Final test accuracy 40% for the pruning-first run and 29% for the no-prune control, one pair of runs. 36,916 of 96,768 LUT inputs (38%) pruned. |

All pin and slice reductions in this repository are analytical estimates from the pruned network structure. No FPGA synthesis or board measurement was run.

## Layout

```
LutNet/        analysis_code/  figures/  results/            + README
RadioML/       models/ data/ training/ analysis/ figures/ results/   + README
RadioML-LUT/   figures/ results/                             + README
```

## Limits

- One seed per setting, so small differences between settings may not be reproducible.
- The RadioML-LUT comparison is a single pair of runs and does not show that pruning helps in general.
- Hardware cost is estimated, not synthesized.
