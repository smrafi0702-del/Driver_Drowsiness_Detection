# Driver Drowsiness Detection System

Deep learning pipeline comparing a **Custom CNN** and **MobileNetV2** across four visual classes (`Closed`, `Open`, `no_yawn`, `yawn`), mapping predictions into three fatigue states (**Alert**, **Mild Fatigue**, **Severe Fatigue**) via decision fusion and simulating a driving session.

## Project Structure

- `Driver_Drowsiness.ipynb` — End-to-end workflow across data preparation, model evaluation, decision fusion, and visualization.
- `plots/` — Generated evaluation charts, confusion matrices, sample predictions, and fatigue progression plots.
- `results/` — Saved evaluation and summary JSON files.

## Notes on Weights & Dataset

- Trained model weights (`.h5`) and the raw dataset archive are stored in **Google Drive** rather than committed directly to GitHub to keep the repository lightweight.
