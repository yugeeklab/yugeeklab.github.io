---
layout: page
title: 'Reading Notes: PointMixup for Point Clouds'
dynamic_title: true
math: true
permalink: /writing/pointmixup/
translation_of: /posts/point-mixup/
---

[PointMixup: Augmentation for Point Clouds](https://arxiv.org/abs/2008.06374) by Yunlu Chen and colleagues takes the idea behind image mixup and asks how to apply it to unordered sets of 3D points. These are my notes on the correspondence problem and the paper's interpolation method.

## Why can't we mix point clouds like images?

An image gives us a common grid. We can combine two images by averaging the values at corresponding pixel locations. Raw point clouds have no equivalent ordering: the point at position `i` in one array does not necessarily match the point at position `i` in the other.

Taking the union can double the number of points if the sets are disjoint. My first thought was to sample a fraction of the points from each input, which preserves the size of the result. The paper discusses this as **point-sampling interpolation**. The open question is whether the resulting geometry supports the same mixture of labels. For example, if the sampled points omit a class-defining feature, the nominal sampling ratio may tell us less than we expect about the shape that remains.

## Interpolating along a shortest path

For two point sets of equal size, the paper uses an optimal one-to-one assignment. It matches each source point to a target point so that the total Euclidean transport cost is as small as possible. This is an Earth Mover's Distance (EMD) problem:

$$
\begin{aligned}
\phi^* &= \arg\min_{\phi}\sum_{i=1}^{N}\lVert x_i-y_{\phi(i)}\rVert_2, \\
d_{\mathrm{EMD}}(X,Y) &= \frac{1}{N}\sum_{i=1}^{N}\lVert x_i-y_{\phi^*(i)}\rVert_2.
\end{aligned}
$$

Then, rather than selecting a subset of points, we move every point partway toward its match. With $\lambda$ between zero and one:

$$
S^{(\lambda)} =
\left\{(1-\lambda)x_i + \lambda y_{\phi^*(i)}\right\}_{i=1}^{N}.
$$

The same weight can combine the training labels. The geometry now changes along a path between the two inputs rather than jumping as different points are sampled. That is what I found useful in the paper's comparison: two sampled mixes can share similar points while carrying different label weights; a shortest-path interpolation gives a more explicit geometric interpretation of the weight.

## Mixing features as well as positions

The paper also extends the idea to an intermediate feature representation. The matched indices are used to mix both coordinates and their associated features:

$$
\begin{aligned}
x_i^{\mathrm{mix}} &= (1-\lambda)x_i + \lambda y_{\phi^*(i)}, \\
z_i^{\mathrm{mix}} &= (1-\lambda)z_i^{(x)} + \lambda z_{\phi^*(i)}^{(y)}.
\end{aligned}
$$

My takeaway: for unordered data, deciding **what corresponds to what** is the key step. Once that is defined, the interpolation itself is straightforward.
