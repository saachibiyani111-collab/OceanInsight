# Training run of the phytoplankton classifier

This folder is the record of how `ai/models/phyto_classifier.onnx` was made. The app
does not need it; it is here so that the numbers the app shows can be checked.

| Path | What it is |
|---|---|
| `training/history.csv`, `training/history.json` | loss and accuracy after every epoch (training sample and validation) |
| `training/training_curves.png` | the same as a picture |
| `training/train_config.json` | every setting, the starting weights and their SHA-256, the environment |
| `training/training_log.txt` | the console output of the run |
| `evaluation/` | everything `ai/training/evaluate_classifier.py` wrote: `evaluation.json`, confusion matrix, per-class figures, calibration plot, the most confident mistakes, one row per test image (`test_predictions.csv`) and the console output |
| `evaluation/first_run/` | the evaluation script was run twice on this network; the model's minimum confidence (fitted on the validation split) was added to the script after the first run. The best-guess figures are identical in both runs; this folder keeps the first run as proof |
| `dataset_split/dataset_manifest.csv.gz` | one row per image with its class, checksum and split (train / val / test); gunzip it to use it |
| `dataset_split/dataset_audit.json` | what the check of the data found: 0 corrupted files, 0 duplicates, 0 near-duplicates |
| `architecture_comparison/` | the short comparison runs made before the full training (3 epochs on 500 images per class): ResNet-18 from ImageNet weights, MobileNetV3-Large from ImageNet weights, ResNet-18 from random weights, and a baseline on hand-made features |

**Not in the repository:** `training/best.pt`, the PyTorch checkpoint of the kept epoch
(45 MB). The exported ONNX network in `ai/models/` is the same weights; the checkpoint is
only needed to continue training or to export again. Ask the maintainer for it, or
retrain with `ai/training/train_classifier.py` (see `docs/TRAINING.md`).

Paths inside `dataset_split/` are relative to the two dataset folders. To use the split on
another computer pass the folders with `--parts` (`docs/TRAINING.md`).

Headline figures, all measured on the 7,228-image test split that was not used for
training or model selection: accuracy 99.39%, balanced accuracy 99.46%, macro-F1 99.29%.
One training run, 5 epochs, 83.6 minutes on 2 CPU cores. The limits of these figures are
in `ai/models/MODEL_CARD.md`.
