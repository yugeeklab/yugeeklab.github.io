---
layout: portfolio-article
title: 'Reading Notes: Classifying Point Clouds with PointNet'
date: '2021-09-19 23:11:00 +0900'
math: true
permalink: /writing/classifying-point-clouds/
translation_of: /posts/classification-cloud-point/
---

I wanted to understand how a neural network could take an unordered point cloud directly as input. These notes focus on the classification side of [PointNet](https://arxiv.org/abs/1612.00593), which also supports segmentation.

## The classification task

PointNet evaluates classification on [ModelNet40](https://modelnet.cs.princeton.edu/), a collection of CAD models grouped into 40 categories. It uses 9,843 training models and 2,468 test models. The input positions are XYZ points sampled from mesh surfaces, without color. The ground truth is the model’s object category, and the classifier outputs one score per category.

Accuracy is the fraction of predictions that are correct. For binary classification:

$$
\frac{TP+TN}{TP+TN+FP+FN}.
$$

The multiclass version is the same idea: divide the number of correct predictions by the total number of examples. Cross-entropy is a common classification loss.

## What makes point clouds different?

- **No defined order.** Unlike time samples in an audio signal, point-cloud points can be shuffled without changing the object.
- **Local geometry matters.** A single point usually tells us little. Its neighbors can reveal a surface, edge, or part.
- **Pose does not change identity.** Rotating or translating a chair does not change its category, so a useful classifier needs some robustness to those changes.

## How PointNet handles those properties

![PointNet architecture with shared pointwise layers, max pooling, and classification and segmentation heads](https://stanford.edu/~rqi/pointnet/images/pointnet.jpg)

*Figure from the [PointNet project](https://stanford.edu/~rqi/pointnet/).*

**Symmetric aggregation.** A symmetric operation does not depend on input order. PointNet applies a shared transformation to each point, then uses max pooling across the points to produce a global feature. Shuffling the points does not change that feature.

**Local and global features.** Classification can use the global feature to assign one label to the entire set. Segmentation combines each point’s own feature with the global feature to make a prediction for that point.

**Learned alignment.** PointNet predicts a transformation for the input coordinates and another for intermediate features. The feature transform adds a regularizer that encourages its matrix to be close to orthogonal:

$$
L_{\mathrm{reg}} = \left\lVert I-AA^T \right\rVert_F^2.
$$

This encourages $AA^T$ to be close to the identity. Orthogonal transforms preserve lengths and angles, so this constrains an otherwise flexible feature transform.
