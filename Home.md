# MLGodotKit

Machine learning and numerical computing utilities for Godot, powered by Eigen.

MLGodotKit provides a growing set of linear algebra utilities and learning primitives designed for data-driven gameplay, reinforcement learning, and in-engine ML experimentation in Godot.

The goal is not to replicate Python ML ecosystems, but to expose practical, performant building blocks that integrate cleanly with Godot’s scripting model.

# Design philosophy

* Thin wrappers, not reimplementations. Core numerical functionality is backed by Eigen and exposed with minimal abstraction.
* sklearn-inspired APIs Learning components follow familiar fit / predict / score semantics.
* Godot-first ergonomics Uses native Godot types (Array, Dictionary) and avoids template-heavy interfaces.
* Incremental and modular Features are added as concrete use cases arise, not as speculative completeness.Welcome to the MLGodotKit wiki!

***
### **Modules**
[`Linalg`](link)

Low-level linear algebra utilities.
Provides common matrix and vector operations, solvers, and decompositions needed for numerical workflows and ML algorithms.

Includes:
* Matrix arithmetic and reductions
* Linear system solvers and least squares
* SVD, QR, LU, eigen decomposition
* Matrix construction and reshaping
***
### **Classes**
[`DTreeNode`](link)

Simple CART classification tree
***
[`NNNode`](link)

Simple linear regression implemented through stochastic gradient descent

***
[`LRNode`](link)
Simple implementation of a neural network