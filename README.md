# Winding Machine Zero Scrap Documentation

## Overview

This repository documents the research and proof of concept developed during my internship at TDK for reducing scrap generation in winding machines.
The project began with a simple question:

**Can scrap generation be predicted before the first defective product is produced?**
Instead of treating scrap as a quality control problem after it occurred, the objective was to investigate whether machine behaviour could be continuously monitored to predict degradation early enough to perform preventive interventions.
Although the complete system required significantly more operational data than was available during the internship, the research resulted in a conceptual framework, simulation models, and process documentation that can support future development.

---

## Problem Statement
Manufacturing scrap directly impacts production cost, machine availability, and material utilization.
Traditional quality control identifies defective products only after scrap has already been generated.
The objective of this research was to explore whether predictive modelling and Digital Twin concepts could help identify degradation before the first scrap occurs.

---

## Research Evolution

### Initial Hypothesis
The initial assumption was that scrap generation could largely be explained by machine parameter optimization.
A simulation model was developed to predict the occurrence of the first scrap based primarily on process parameters.
During validation, the model failed to accurately predict the first occurrence of scrap.
This failure revealed that scrap generation is a systems problem rather than a single-variable optimization problem.

---

## Proposed Framework
The final concept evolved into three complementary analytical models.
### Model 1 — Machine Degradation Model
Studies natural wear mechanisms including:
* Mechanical wear
* Thermal degradation
* Frictional behaviour
* Progressive machine deterioration

Objective:
Predict when natural degradation reaches a critical threshold leading to scrap generation.

---
### Model 2 — Operator Behaviour Model
Studies process variation introduced by human interaction.
Factors include:
* Incorrect machine adjustments
* Operator skill differences
* Manual parameter variation

Objective:
Identify production losses caused by operational decisions rather than machine health.

---

### Model 3 — Process Parameter Optimization
Studies software and process settings including:
* Machine configuration
* Operating parameters
* Process optimization

Objective:
Determine parameter combinations that maximize production stability.

---

## Predictive Maintenance Concept
The proposed framework introduces three operational zones.
**Green Zone**
Machine operates under healthy conditions.

**Yellow Zone**
Approximately 70% degradation has occurred.
Preventive maintenance is recommended.

**Red Zone**
Conditions indicate imminent or actual scrap generation.
Maintenance should already have occurred before reaching this stage.

---

## Technical Approach
* Manufacturing workflow analysis
* Process observation
* Simulation-based modelling
* Predictive maintenance concepts
* Digital Twin inspired architecture
* Root cause decomposition
* Systems thinking approach

---

## Current Status
Proof of concept completed.
The project requires long-term production data for model validation and statistical calibration.
Further work would involve sensor integration, continuous machine monitoring, and machine learning models trained on historical degradation patterns.

---

## Key Learning

The biggest outcome of this research was not the model itself.
It was realizing that manufacturing problems rarely have single-variable solutions.
The project evolved from optimizing machine parameters to understanding interactions between machine degradation, operator behaviour, and process conditions as one integrated system.
This shift fundamentally changed the way I approach engineering and complex system design.
