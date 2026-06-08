# SignCV

Official implementation for the EAI-KDD'26 oral paper:

**SignCV: A Sign-Consensus Vector Probe for Model-Dependent Multi-Attribute Bias Geometry**

Kyungmin Kwon, SeungHun Han, HaYoung Oh
The 5th Workshop on Ethical Artificial Intelligence: Methods and Applications, co-located with ACM SIGKDD 2026.

## Overview

SignCV is a sign-consensus vector probe for analyzing whether multi-attribute bias-associated parameter directions can be shared across large language models. The method extracts per-attribute LoRA update directions, applies within-axis sign consensus, measures cross-axis survivor rates, and evaluates projection-based edits on BBQ.

This repository contains the reproducibility pipeline used for the SignCV experiments, including:

* BBQ preprocessing and shared evaluation file generation
* Per-attribute LoRA training
* Within-axis sign-consensus merging
* Cross-axis sign-intersection analysis
* Projection-based debiasing
* BBQ evaluation and baseline comparison

## Repository Structure

```text
.
├── data/                         # BBQ-format data files
├── checkpoints/                  # Model checkpoints and evaluation outputs
├── bias_vector/                  # Bias-vector baseline artifacts
├── prepare_bbq_shared.py          # Shared BBQ preprocessing
├── train_lora_axis.py             # Per-attribute LoRA training
├── merge_sign_consensus.py        # Sign-consensus vector construction
├── project_debias.py              # Projection-based model editing
├── apply_debias.py                # Bias-vector baseline editing
├── eval_bbq.py                    # BBQ evaluation
├── eval_compare_bbq.py            # Baseline vs. SignCV comparison
├── run_signcv.sh                  # Linux SignCV pipeline script
├── run_compare_bbq.sh             # Linux BBQ comparison script
└── run_signcv.ps1                 # Windows PowerShell pipeline script
```

## 1. Prepare Shared BBQ Files

```bash
python prepare_bbq_shared.py \
  --data_mode json \
  --input_json data/bbq_raw.json \
  --output_dir data
```

This produces:

```text
data/bbq_forget_set.json
data/bbq_eval_data.json
```

## 2. Run the SignCV Pipeline

For a dry run:

```bash
chmod +x run_signcv.sh
DRY_RUN=true bash run_signcv.sh
```

For a full run:

```bash
DRY_RUN=false bash run_signcv.sh
```

## 3. Run BBQ Evaluation and Comparison

```bash
chmod +x run_compare_bbq.sh
BBQ_RAW_JSON=data/bbq_raw.json \
SIGNCV_MODEL_PATH=checkpoints/signcv_debiased/k_0.5 \
bash run_compare_bbq.sh
```

Main outputs:

```text
checkpoints/eval_bias_bbq.json
checkpoints/eval_signcv_bbq.json
```

## Notes

* `run_signcv.sh` and `run_compare_bbq.sh` are intended for Linux servers or containers.
* `run_signcv.ps1` is provided for Windows PowerShell.
* Long-running experiments should be executed with `tmux` or `screen` on shared GPU servers.
* Large model checkpoints are not included in this repository.

## Citation

If you use this repository, please cite:

```bibtex
@inproceedings{kwon2026signcv,
  title     = {SignCV: A Sign-Consensus Vector Probe for Model-Dependent Multi-Attribute Bias Geometry},
  author    = {Kwon, Kyungmin and Han, SeungHun and Oh, HaYoung},
  booktitle = {The 5th Workshop on Ethical Artificial Intelligence: Methods and Applications, co-located with ACM SIGKDD},
  year      = {2026}
}
```
