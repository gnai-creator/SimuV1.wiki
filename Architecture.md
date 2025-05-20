# SageAxiom-ARC-Solver Architecture

The SageAxiom-ARC-Solver is designed to address the Abstraction and Reasoning Corpus (ARC) challenge by training and evaluating a set of deep learning models on a variety of visual reasoning tasks. It leverages modular components and ensemble strategies to maximize task generalization.

## Overview

The solver operates in two main phases:

1. **Training Phase**: Multiple models are trained independently per task.
2. **Inference Phase**: Trained models participate in a voting-based consensus mechanism ("debate") to produce final outputs.

---

## Core Modules

### 1. `main.py`

Orchestrates training and evaluation. It handles dataset loading, model training, saving/loading, and dispatching models to the debate mechanism for final predictions.

### 2. `sage_debate_loop.py`

Implements the multi-model consensus process. Each model proposes a solution, and a majority vote determines the output. If no consensus is reached, further rounds are executed up to a defined limit.

### 3. `core_*.py`

Defines different architectures:

* `core_a.py`: Full SageAxiom model with all advanced modules.
* `core_b.py` to `core_e.py`: Variants with selectively included components.

### 4. `neural_blocks.py`

Contains modular building blocks such as:

* LearnedRotation
* PositionalEncoding2D
* EnhancedEncoder
* AttentionOverMemory
* OutputRefinement

### 5. `metrics_utils.py`

Provides visualization and diagnostic tools:

* Confusion matrices
* Training curves
* Prediction visual debugging

### 6. `losses.py`

Includes a masked sparse categorical loss tailored for grid-based classification tasks.

### 7. `runtime_utils.py`

Offers logging, timing, and tensor shaping utilities to streamline execution.

---

## Data Handling

Each ARC task contains a set of input-output grid pairs. These are processed into tensors, padded to a uniform shape, and converted into one-hot encoded representations with a fixed vocabulary size.

---

## Model Training Strategy

* Up to 5 models are trained per task (configurable).
* Each model is allowed a bounded time to train.
* Early stopping and learning rate scheduling are used to optimize convergence.
* If a model already exists on disk, it is loaded instead of retrained.

---

## Debate Mechanism

The conversational loop handles inference:

* Multiple models vote on a prediction.
* Voting continues until a majority is reached.
* The result is logged and saved for each task.

This mechanism allows exploiting the diversity of model variants for better generalization across ARC task formats.

---

## Evaluation

The solver tracks:

* Training accuracy per task
* Final prediction correctness via majority voting
* Aggregated model performance

Evaluation logs are saved for further analysis.

---

## Extensibility

The architecture is designed to be modular:

* Additional models can be introduced by defining new `core_*.py` files.
* The debate logic can be adapted to alternate consensus strategies.
* New visualization or loss functions can be plugged in easily.

---

This architecture enables systematic experimentation with model variation and ensemble behavior to tackle the ARC challenge effectively.
