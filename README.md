# 50.040 Natural Language Processing Project Group 7

Clone this repo:

```
https://github.com/furrbeebs/Natural-Language-Processing-Project.git
```

Download the [XNLI-1.0](https://dl.fbaipublicfiles.com/XNLI/XNLI-1.0.zip) and [XNLI-MT-1.0.](https://dl.fbaipublicfiles.com/XNLI/XNLI-MT-1.0.zip) datasets, and place them in the root directory:
```
Natural-Language-Processing-Proejct/
|-- config.py
|-- utils.py
|-- optimizer_test.npy
|-- default_final_project.ipynb
|-- pretrain.txt
|-- XNLI-1.0/
|-- XNLI-MT-1.0/
```

Each model run's weights file `model.pt` is too large for git. Make sure to download them from the [GPU cluster](http://login2.gpucluster.sutd.edu.sg/user/50040_group_7/lab) if you want to evaluate / run predictions on the model locally. 


## Run the Notebook
To generate the outputs for default tasks 1 and 2, run the cells sequentially. The notebook deviates from the original default project notebook starting from the section `Shared NLI Training and Evaluation`. It provides the function `run_nli_training` for the rest of the finetuning training runs, including full hyperparameter tuning of the Task 2 model, as well as LoRA hyperparameter tuning and finetuning on the augmented dataset (both full and LoRA) for Task 3.  

### Hyperparameter tuning
See the hyperparameter experiment cells for examples (e.g. "Experiment 1: Learning Rate 5e-4"). To conduct a finetuning run with parameters of your choice, set the following variables, and call `run_nli_training`:

| Variable | Current value | Description |
|---|---|---|
| `EPOCHS` | `1` | Number of passes through the training dataset. The current runner supports one epoch. |
| `BATCH_SIZE` | `4` | Number of training examples per batch. Each batch produces one optimizer update. |
| `LR` | `2e-5` | Learning rate used by AdamW; controls the size of parameter updates. |
| `WEIGHT_DECAY` | `0.01` | AdamW’s decoupled weight-decay coefficient, used to regularize model parameters. |
| `CORRECT_BIAS` | `True` | Enables correction of the initial bias in AdamW’s first- and second-moment estimates. |
| `SEED` | `2026` | PyTorch random seed, controlling random initialization and stochastic operations such as dropout. |
| `SHUFFLE_SEED` | `2026` | Separate seed controlling the training-example order, allowing consistent ordering across experiments and checkpoint resumption. |
| `SAVE_EVERY` | `2000` | Checkpoint-saving interval, measured in optimizer steps. A checkpoint is also saved when the training invocation ends. |
| `PRINT_EVERY` | `500` | Interval between explicit training-loss messages, measured in optimizer steps. |
| `RUN_STEPS` | `None` | Maximum **additional** optimizer steps for this invocation before pausing. `None` completes all remaining steps in the epoch. |
| `EVAL_BATCH_SIZE` | `16` | Batch size for computing dev/test loss. Generation-based accuracy evaluation separately uses batch size `1`. |
| `USE_LORA` | `False` | Selects the training method: `False` updates all model parameters; `True` trains only the Q/V LoRA adapter parameters. |
| `AUGMENTED` | `True` | Selects the training dataset: `True` uses the dataset with selected original examples replaced by augmented pairs; `False` uses the original dataset. |
| `RUN_NAME` | `"full_ft_aug_lr2e-5"` | Unique experiment name, used to construct its output-directory path. |
| `RUN_DIR` | `TASK2_RUNS_DIR / RUN_NAME` | Directory containing this run’s checkpoints, final model, logs, metrics and predictions. `TASK2_RUNS_DIR` supplies the parent directory; an explicit path can also be used. |

The function saves training results to the model directory `RUN_DIR`. After training, it calls `evaluate_nli_run` to generate the model's performance results on the XNLI dev and test sets. The run directory should include the following files:

| File | Contents / purpose |
|---|---|
| `model.pt` | Final model weights. For LoRA, includes the frozen base-model weights and trained adapter weights. |
| `checkpoint.pt` | Resumable training state: model weights, optimizer state, completed step count, losses, configuration, accumulated measurements and CPU/CUDA random states. Saved periodically and when pausing; removed after the final model and training log are saved. |
| `train_log.json` | Training configuration, dataset fingerprint, completed steps, raw per-step losses, cumulative average losses, parameter counts and resource measurements. Written when training completes. |
| `training_measurements.json` | Training time, peak allocated GPU memory in MiB, completed steps, completion flag, GPU name and PyTorch version. Also written when pausing. Training time excludes checkpoint writing, final saving and evaluation. |
| `dev_metrics.json` | Development-set accuracy (`dev_acc`), mean label-token loss (`dev_loss`) and example count (`dev_examples`). |
| `test_metrics.json` | Test-set accuracy (`test_acc`), mean label-token loss (`test_loss`) and example count (`test_examples`). |
| `metrics.json` | Combined training metadata and dev/test metrics. Also preserves any previously computed HANS metrics. Excludes the full loss-history lists. |
| `dev_accuracy.txt` | Development accuracy expressed as a percentage. |
| `test_accuracy.txt` | Test accuracy expressed as a percentage. |
| `xnli_dev_predictions.csv` | Original development examples, with generated predictions (`pred`) and reference label IDs (`gold_id`). |
| `xnli_test_predictions.csv` | Original test examples, with generated predictions (`pred`) and reference label IDs (`gold_id`). |


### HANS Dataset Evaluation
To also evaluate a model run on the HANS dataset, call `evaluate_hans_run`, which generates the following files in the run's directory:

| File | Contents / purpose |
|---|---|
| `hans_predictions.csv` | HANS examples, including premise, hypothesis, binary gold label, subcase and generated prediction (`pred`). Predictions retain the NLI IDs: `0` means entailment; `1` and `2` both count as non-entailment for HANS scoring. |
| `hans_metrics.json` | Overall accuracy, entailment accuracy, non-entailment accuracy, false-entailment rate and invalid-prediction rate. Values are fractions between `0` and `1`. |
| `metrics.json` | Adds or updates HANS metrics while preserving existing training and dev/test results. If this file does not exist, creates it with HANS metrics only. |


### Build It Break It Challenge

The `build_it_break_it` directory contains `test.csv` which contains the premise / hypothesis pairs for the challenge, and `sample_submission.csv`, serving as a template for the Kaggle submission file. To generate predictions on the Kaggle dataset using a certain model run, set `SAVE_DIR` to the run's directory and call `export_kaggle_submission`.  


