# Dataset Research

## 1. Introduction

This document records potential datasets for developing and evaluating the Urban Waste Hotspot Intelligence platform.

The project requires different types of data for Computer Vision, geographical analysis, and waste accumulation prediction.

## 2. TACO Dataset

**Full Name:** Trash Annotations in Context

**Purpose:** Waste object detection and segmentation.

**Potential applications:**
- Identifying visible litter.
- Detecting individual waste objects.
- Analysing different waste categories.

**Source:** https://zenodo.org/records/3354286

## 3. TrashNet Dataset

**Purpose:** Waste image classification.

**Potential applications:**
- Learning basic waste categories.
- Experimenting with CNN-based image classification.
- Comparing classification approaches.

**Limitation:** Its relatively simple image backgrounds may not represent real roadside litter conditions.

## 4. OpenLitterMap

**Purpose:** Geographical litter observations.

**Potential applications:**
- Mapping litter observations.
- Analysing geographical patterns.
- Exploring location-based waste trends.

**Source:** https://openlittermap.com/

## 5. Additional Data Requirements

The project will also require location-based historical observations containing:

- Geographical coordinates.
- Date and time of observation.
- Waste categories.
- Approximate litter quantity or visible item count.
- Cleanup date.
- Follow-up observation.
- Intervention performed, if any.

These records will help us investigate recurring waste accumulation and evaluate preventive actions.

## 6. Dataset Selection Strategy

Datasets will be evaluated based on:

1. Relevance to the project.
2. Number and quality of images.
3. Availability of annotations.
4. Geographical relevance.
5. Licensing and usage permissions.
6. Suitability for machine-learning experiments.

## 7. Current Status

Dataset research is ongoing. Final dataset selection will happen after inspecting the available data, annotations, licensing conditions, and limitations.
