# Uber-Surge-Multiplier-Prediction

This repository contains a machine learning project focused on predicting ride surge multipliers by integrating real-time weather patterns with transportation data.

## Notebook Overview

The ModelPrediction.ipynb notebook handles the challenges of merging high-frequency ride logs with hourly weather updates, engineering time-based features, and training a classifier to identify high-demand price spikes.

## Problem Statement

Ride-sharing platforms use dynamic pricing to balance driver supply and rider demand. The goal of this project is to predict the Surge Multiplier ($S$), which scales the base fare during peak periods:
$$Total Fare = (Base + Distance + Time) \times S$$
The model aims to accurately classify $S$ into discrete tiers (e.g., 1.0x, 1.5x, 2.5x) based on environmental and temporal triggers.

## Dataset Source

The data is sourced from GitHub.

## Key Concepts 

| Feature                  | Description |
|--------------------------|------------|
| distance                 | The primary numerical driver for base price calculation. |
| hour/day                 | Temporal features capturing rush hour and weekend demand cycles. |
| rain/temp                | Enviornmental factors affecting rides |

## Notebook Structure

The analysis is organized into the following logical sections:
1. Imports and Data Loading
2. Data Merging and Feature Engineering 
3. Data Splitting and Model Training
4. Model Prediction and Evaluation
