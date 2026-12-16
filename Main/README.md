# Crack Detection in 3D-Printed Metals Using Machine Learning

## Aim

1. Identify the best possible processing parameters for 3D printing of metals using Machine Learning.
2. Understand how different processing conditions (printing parameters) affect the properties of the final material.

---

## Overview

The goal of this project is to find the best possible parameters for metal 3D printing. Directly searching for "best parameters" is difficult, so the problem is reduced to a more fundamental, measurable one:

```
Best processing parameters
        ↓
High strength
        ↓
Fewer cracks in the microstructure
        ↓
Lower crack density
```

### Why cracks?

Every material contains cracks, and they can be observed in its microstructure. The properties of a material cannot be changed directly. They change only through changes in the microstructure. Processing parameters influence the microstructure, and the microstructure in turn determines the properties:

```
Processing parameters → Microstructure → Material properties
```

Crack density is therefore used as a measurable indicator of how good a set of printing parameters is.

---

## Approach

The task is formulated as a **supervised machine learning problem**: the model is trained on inputs with known outputs, and is then used to predict the output for unseen inputs.

1. **Crack detection from images.** A model is trained on optical micrographs of the microstructure, produced at different processing parameters, together with their labelled crack masks.
2. **Parameter-aware model.** A second model takes **two inputs**, the processing parameters and the optical micrograph, and produces a crack mask.
3. **Crack density.** Crack density is calculated from the predicted mask and used to compare processing conditions.

```
Optical micrograph   ─┐
                      ├─→ Model ─→ Crack mask ─→ Crack density
Processing parameters ┘
```

## Evaluation

- The dataset is split into training, validation and test sets **by sample**, so that images from the same sample never appear in both training and test data.
- Predicted masks are compared with manually checked masks.
- Crack density is computed from the predicted masks and compared with the labelled ones.

---

## Status

This project is under development.

---

## Author

Mayank, under the guidance of Dr. Sumanth Nani Enugala
