# SimuV1 Wiki

Welcome to the official wiki for **SimuV1**, the cortex-inspired neural network engineered to conquer ARC-style abstract reasoning with the grace of a geometric deity and the patience of a caffeinated monk.

---

## 🔷 Overview

SimuV1 is a modular neural architecture inspired by biological vision systems. It specializes in learning and solving ARC (Abstraction and Reasoning Corpus) tasks by recognizing spatial patterns, symmetries, and color permutations with minimal supervision.

Rather than generalize across tasks, SimuV1 becomes a micro-expert for each. It resets, refocuses, and conquers.

---

## 📦 Components

### 1. **FractalBlock**

A multi-scale convolutional unit that allows deep local context encoding. Think of it as a cross between an inception module and a Tetris player.

### 2. **LearnedFlip & DiscreteRotation**

These layers help the model learn symmetry-invariant representations. They decide whether to mirror, rotate, or ignore.

### 3. **PositionalEncoding2D**

Spatial awareness for grid cells, inspired by Transformers but adjusted for the 2D grid world.

### 4. **LearnedColorPermutation**

A layer that lets the model learn and normalize arbitrary color encodings (because ARC doesn’t believe in consistent palettes).

### 5. **AttentionOverMemory**

A light-touch attention mechanism over feature maps that boosts local reasoning. The model's equivalent of squinting.

### 6. **Presence Head**

A classifier that predicts where objects should exist. Optional, but cool.

---

## 🔁 Workflow Per Task

Each task in the ARC dataset is treated independently. The process goes like this:

1. **Preprocess**: One-hot encode input and output grids.
2. **Initialize Model**: Fresh `SimuV1` instance.
3. **Train**: Fast convergence (5-20 cycles) using `EarlyStopping`.
4. **Predict**: Apply the trained model to test input.
5. **Debug**: Visualize input/prediction pair.

This cycle is repeated per task. There is no cross-task memory. Each task is a blank slate.

---

## 🧠 Design Philosophy

SimuV1 isn't about generalization. It's about perfection in microcosms. Each task is a world. Each training cycle is rebirth. Each prediction is an act of localized enlightenment.

---

## ⚠️ Known Challenges

* Tasks with dynamic or mismatched input/output shapes may break the rigid model layout.
* ARC tasks expecting complex symbolic logic may require auxiliary modules.
* Continual learning not supported. Intentionally. Let it forget.

---

## 🧪 For Researchers

SimuV1 is ideal for studying:

* Visual abstraction
* Neural symmetry learning
* Local pattern cognition
* Gridworld inductive bias exploitation

Feel free to fork, mutate, or turn this into a GPU-hungry fever dream.

---

## 📬 Contact

For feedback, contributions, or existential revelations, open an issue or scream into a quantized void near you.

---

> "SimuV1 doesn't see the world. It replicates what it remembers never forgetting."

---

**Return to the [[SimuV1 GitHub Repository](https://github.com/gnai-creator/SimuV1)](https://github.com/gnai-creator/SimuV1)**