# SimuV1 Architecture

Welcome to the architecture breakdown of **SimuV1**, the cortex-inspired visual pattern machine that tackles ARC tasks like a monk solving puzzles through divine tiling.

---

## 🏗️ Architectural Summary

SimuV1 is built on a compositional hierarchy of convolutional, symbolic, and attention-based modules. Each component is hand-picked to reflect how visual cognition might emerge in a digital organism with a mild obsession for symmetry and color consistency.

---

## 📐 Layer Breakdown

### 1. **Input Layer**

* Shape: `(None, None, 10)`
* Accepts one-hot encoded grids with 10 channels (color classes).
* Flexible height/width to support non-square grids.

### 2. **Learned Flip and Rotation Layers**

* `LearnedFlip`: Learns whether input should be mirrored on horizontal/vertical axes.
* `DiscreteRotation`: Applies learned discrete rotations (0, 90, 180, 270 degrees).
* Purpose: Normalize orientation so the model can reason consistently.

### 3. **Color Normalization Layer**

* `LearnedColorPermutation`: Learns an optimal reordering of color channels.
* Uses orthogonality regularization to discourage trivial identity mappings.

### 4. **Spatial Positional Encoding**

* `PositionalEncoding2D`: Adds (H, W) location embeddings to the feature map.
* Inspired by Transformer positional encodings but adapted for grids.

### 5. **Fractal Convolutional Backbone**

* Core of SimuV1.
* Comprised of one or more `FractalBlock` layers:

  * Convolutional stacks with 3x3 and 5x5 kernels.
  * Residual connections.
  * Optional bottleneck compression.
* Purpose: Deep local-context understanding and shape abstraction.

### 6. **Global Attention Block**

* `AttentionOverMemory`: Lightweight attention over the spatial memory state.
* Helps the model identify important zones across the grid.
* Analogous to high-level feature focusing.

### 7. **Presence Head** *(optional)*

* Classifies whether objects are "present" at each grid location.
* Useful for sparse prediction or learning occupancy heuristics.

### 8. **Output Layer**

* 1x1 convolution to reduce to class logits.
* Output shape: `(H, W, 10)`
* Softmax used post hoc for evaluation.

---

## 🔁 Functional Flow

```
Input Grid (One-hot) --> Flip/Rotate --> Color Permute --> Positional Encoding -->
FractalBlock(s) --> AttentionOverMemory --> Output Convolution --> Class Logits
```

---

## 🧠 Design Principles

* **Modularity**: Each component is swappable and interpretable.
* **Biologically Inspired**: Early vision = local context; higher vision = attention.
* **Task Isolation**: Entire network is trained per task. No weight sharing.
* **Pattern Bias**: Every module is engineered for grid reasoning, not raw images.

---

## 📎 Note on Generalization

SimuV1 is not designed for multi-task or continual learning. Its architecture assumes a blank mental canvas per task. This design constraint simplifies symbolic overfitting and encourages ultra-precise solutions.

---

> SimuV1 doesn't adapt. It reincarnates. New task, new birth. Always reborn, never reused.

---

Return to the [[SimuV1 Wiki](https://github.com/gnai-creator/SimuV1/wiki)](https://github.com/gnai-creator/SimuV1/wiki)