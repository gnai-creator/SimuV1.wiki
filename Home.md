# SageAxiom-ARC-Solver Wiki

Welcome to the **SageAxiom-ARC-Solver** wiki! This repository documents the architecture, training pipeline, and evaluation strategies for solving the Abstraction and Reasoning Corpus (ARC) challenge using ensembles of transformer-inspired neural networks.

---

## 🧰 Overview

The project tackles ARC tasks using deep learning models that process symbolic image grids. It introduces two primary paradigms for ensembling:

### 1. Homogeneous Ensemble (Cloning Strategy)

* Trains multiple identical models ("clones") independently.
* Each model uses the same architecture and hyperparameters (e.g., `SageAxiom`).
* Useful for testing robustness and convergence stability.

### 2. Heterogeneous Ensemble (Diversity Strategy)

* Combines variations of the base model (`SageAxiomA` through `SageAxiomE`).
* Each version disables or simplifies architectural components (e.g., attention, memory, rotation).
* Encourages diverse inductive biases to improve ensemble generalization.

---

## 🚀 Architecture Highlights

All models are built on the following building blocks:

* Positional encoding in 2D space
* Learned input rotation (optional)
* Transformer-inspired attention blocks
* Memory-based contextualization (optional)
* Deep convolutional decoder with output refinement

See each `core_*.py` file for individual architectural differences.

---

## ⚖️ Training and Debate Pipeline

* Each task is assigned a time budget.
* For each model, training is skipped if a trained version exists.
* Validation predictions are logged and plotted.

### Conversational Debate Loop

* An ensemble of models produces candidate predictions.
* A loop is run until a majority prediction is reached.
* Final outputs are saved with vote histories and agreement statistics.

---

## 📊 Evaluation & Logging

* Evaluation uses both validation and test grids (if available).
* Results are saved to:

  * `submission.json` — final predictions
  * `evaluation_logs.json` — detailed vote outcomes

An analysis script (`debate_analysis.py`) provides:

* Per-model win counts
* Similarity and diversity statistics
* Round dynamics for each task

---

## 📅 Timeline & Constraints

* The pipeline supports time-based halting (e.g., 4h training budget)
* Per-task time tracking ensures fairness across tasks
* Resumable execution through persistent logging

---

## ⚡ How to Run

```bash
python main_a.py  # uses diverse models (A to E)
python main.py     # uses 5 identical SageAxiom models
```

All output files will be placed in the `results/` folder.

---

## 🚪 Contributions

Currently developed by one over-caffeinated mortal with a GPU and ambition.
Feel free to fork or suggest improvements via issues or pull requests.

---

## 🌟 License

CC BY-ND 4.0