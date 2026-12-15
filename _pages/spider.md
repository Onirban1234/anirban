---
permalink: /research/spider/
title: "Data-Driven Physics Discovery in Multiphase Turbulence"
layout: single
author_profile: true
---

{% include research-project-style.html %}

Georgia Tech | Ongoing research
{: .research-project-meta}

## Overview

Discovering governing physical relationships directly from data
is an emerging direction in scientific machine learning.
Unlike conventional black-box predictive models, equation
discovery seeks to identify interpretable mathematical
relationships underlying complex physical systems.

This project investigates data-driven physics discovery in
incompressible two-phase turbulent flows using direct numerical
simulation (DNS) data.

## Research Contributions

### Methodology

The project explores SPIDER, a sparse regression-based
framework for discovering governing physical relationships
from spatiotemporal data.

The approach leverages physical principles such as symmetry,
locality, and smoothness to constrain the search space and
identify physically meaningful mathematical relationships.

$$
\frac{\partial\mathbf{u}}{\partial t}
+(\mathbf{u}\cdot\nabla)\mathbf{u}
=-\frac{\nabla p}{\rho}
+\nu\nabla^2\mathbf{u}
+\gamma\kappa\nabla\phi
$$

$$
\nabla\cdot\mathbf{u}=0
$$

### Research Objectives

- Discover interpretable physical relationships directly
  from multiphase turbulent flow data.
- Investigate sparse mathematical representations of
  two-phase flow dynamics.
- Leverage physical constraints to guide equation discovery.
- Assess the robustness of discovered relationships across
  different physical regimes.

## Preliminary Findings

Preliminary results have been obtained using DNS data of
incompressible two-phase turbulence. Ongoing research focuses
on evaluating the accuracy, robustness, and physical
consistency of the discovered relationships.

## Research Areas

- Multiphase turbulence
- Equation discovery
- Sparse regression
- Direct numerical simulation

## Publications and Resources

[SPIDER methodology and governing equations](#methodology)
