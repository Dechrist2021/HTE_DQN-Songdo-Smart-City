# HTE-DQN: Heterogeneous Treatment Effects for Toll Detection in Smart Cities

## Overview

This repository contains the implementation of **HTE-DQN**, a framework that integrates Heterogeneous Treatment Effect (HTE) estimation into Deep Q-Networks to identify which vehicle-class features drive treatment effect heterogeneity in toll detection.

Standard DQN treats all traffic conditions uniformly, failing to answer a critical policy question: *For whom does toll detection work, and by what mechanism?* HTE-DQN addresses this gap by enabling direct comparison of vehicle-class features—speeds, decelerations, or their combination—as drivers of heterogeneous treatment effects.

## Key Findings

- **Deceleration features** substantially improve true negative detection (correct identification of non-toll periods) compared to baseline DQN
- **Deceleration alone** achieves the most balanced performance between toll and no-toll detection
- **Baseline DQN** without HTE defaults to a biased "always toll" policy
- **Braking behavior heterogeneity**, not just speed reduction, is the key mechanism for vehicle-class specific toll detection


## Dataset

The Songdo dataset contains traffic trajectories collected via 10 synchronized drones over 3 days (Oct 4-6, 2022) at 20 intersections in Songdo International Business District, South Korea.

**Key characteristics:**
- ~700,000 unique vehicle trajectories
- 30Hz temporal resolution
- Vehicle classes: Car (0), Bus (1), Truck (2), Motorcycle (3)
- Features: timestamp, speed, acceleration, coordinates, road section, lane number

**Source:** KAIST/EPFL, Zenodo DOI: 10.5281/zenodo.13828384

## Synthetic Toll Injection

The synthetic toll injection creates realistic heterogeneous treatment effects with class-specific sensitivity:

| Vehicle Class | Sensitivity | Deceleration Penalty |
|---------------|-------------|----------------------|
| Car/Van       | 1.0x        | Baseline             |
| Bus           | 0.4x        | Low                  |
| Truck         | 3.0x        | High (3x cars)       |
| Motorcycle    | 0.2x        | Very low             |

Vehicles within 500m of an intersection receive a deceleration penalty proportional to their sensitivity and distance to the intersection.

## Feature Configurations

Four feature configurations are compared:

| Configuration | Features | Purpose |
|---------------|----------|---------|
| BASELINE      | 8 features (volume, ratios, congestion) | No HTE information |
| + SPEEDS      | BASELINE + 4 class-specific mean speeds | Test speed-driven HTE |
| + DECEL       | BASELINE + 4 class-specific mean decelerations | Test deceleration-driven HTE |
| + FULL        | BASELINE + speeds + decelerations | Test combined effect |

## DQN Architecture

**Hyperparameters:**
- Discount factor (γ): 0.95
- Exploration (ε): 0.5 → 0.01 (decay: 0.99)
- Batch size: 16
- Replay memory: 1000
- Target network update: every 20 steps

## Reward Structure

| Action | Actual Toll | Reward |
|--------|-------------|--------|
| Predict Toll | Active | +2 |
| Predict No Toll | Inactive | +2 |
| Predict Toll | Inactive | -3 |
| Predict No Toll | Active | -3 |

This balanced reward structure prevents the agent from defaulting to trivial "always toll" policies.

## Training Protocol

Training alternates between toll and control episodes:
- Even episodes: Toll data (synthetic toll injection)
- Odd episodes: Control data (no toll)

This ensures the agent learns to distinguish between conditions rather than exploiting spurious correlations.
