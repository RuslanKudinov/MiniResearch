# Label Smoothing Experiment on CIFAR-10 with ResNet18

This repository contains a controlled experiment comparing baseline Cross-Entropy loss against Label Smoothing (epsilon=0.1) on CIFAR-10 using a ResNet18 architecture. The project includes code to run the experiments, analyze results, generate visualizations, and produce a draft scientific paper.

## Project Structure

- `code/`: Contains the implementation and results.
  - `train.py`: Script to train models for baseline and label smoothing experiments.
  - `loss.py`: Loss function implementations.
  - `model.py`: ResNet18 model adapted for CIFAR-10.
  - `analyze_results.py`: Aggregates metrics, generates plots, and creates reports.
  - `runs/`: Experiment outputs (metrics, configs, checkpoints).
  - `*.csv`, `*.png`: Generated results and visualizations.
- `paper.tex`, `paper.pdf`: LaTeX source and compiled PDF of the draft paper.
- `AGENTS.md`: Instructions for the experiment and paper generation.
- `root.tex`: IEEE conference paper template.

## Requirements

- Python 3.8+
- PyTorch 2.0+
- Torchvision
- Matplotlib
- Pandas
- Scikit-learn
- LaTeX (for PDF compilation, e.g., MiKTeX or TeX Live)

Install Python dependencies:
```bash
pip install torch torchvision matplotlib pandas scikit-learn
```

## Running the Experiment

The experiments have already been executed with seeds 42, 0, 17 for both baseline and label smoothing. To rerun:

1. Train models:
   ```bash
   cd code
   python train.py --mode baseline --seed 42
   python train.py --mode ls --seed 42
   # Repeat for other seeds
   ```

2. Analyze results:
   ```bash
   python analyze_results.py
   ```

This generates aggregated metrics, plots (`validation_loss.png`, `tsne_*.png`), and `report.md`.

## Generating the Paper

The draft paper is already compiled to `paper.pdf`. To regenerate:

1. Ensure results are in `code/`.
2. Compile LaTeX:
   ```bash
   pdflatex paper.tex
   pdflatex paper.tex  # Run twice for references
   ```

The paper follows IEEE conference format and includes all required sections.

## Results Summary

- **Baseline**: Final validation accuracy 0.9061 ± 0.0004, loss 0.2828 ± 0.0029.
- **Label Smoothing**: Final validation accuracy 0.9139 ± 0.0003, loss 0.6982 ± 0.0033.
- Label smoothing improves accuracy but increases loss, supporting the hypothesis of reduced overconfidence.

## License

See `code/LICENSE` for details.

## Contributing

This is an educational project. Feel free to fork and experiment.