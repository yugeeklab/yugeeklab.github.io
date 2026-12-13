---
layout: portfolio-article
title: 'Deep Learning for LiDAR: 3D Detection and Data Augmentation'
date: '2021-09-12 23:11:00 +0900'
permalink: /writing/lidar-and-deep-learning/
translation_of: /posts/lidar-deep-learning/
---

While reading a paper on data augmentation for LiDAR, I found a useful overview of research in the area. These are my notes from 2021.

## 3D object detection

One way to group 3D detectors is by how they represent the input:

- **Projection- or view-based methods** project the cloud into one or more views.
- **Voxel-based methods** divide 3D space into cells. VoxelNet and SECOND are examples.
- **Point-based methods** work directly with the sampled points. PointRCNN is one example. PointPillars takes a related approach: it groups points into vertical columns and passes a bird’s-eye-view feature map to a 2D detection network.

Some methods combine representations. PV-RCNN, for example, combines voxel and point-level features.

## LiDAR data augmentation

I noted three broad approaches:

- **Simulation:** generate data virtually, for example with Unreal. Differences between simulated and real data make domain adaptation important.
- **Real plus synthetic:** insert synthetic objects into data collected by a LiDAR sensor.
- **Global transformations:** rotate or crop a point cloud much as we transform an image.

The papers I noted cover different tasks: InstaBoost augments images for instance segmentation; [PointMixup](/writing/pointmixup/) adapts mixup to point clouds; GT-Aug is used for object detection; and PointAugment is used for object classification.
