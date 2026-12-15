---
permalink: /research/stokes-solver/
title: "Scalable Spectral Stokes Solver for Time-Periodic Flows"
layout: single
author_profile: true
---

{% include research-project-style.html %}

Cornell University | 2019–2021
{: .research-project-meta}

## Overview

Conventional time-domain simulations of unsteady flows
in complex geometries can be computationally expensive,
particularly for time-periodic systems such as cardiovascular
flows.

This research developed a scalable spectral formulation
of the unsteady Stokes equations, transforming the original
time-dependent problem into a series of independent
frequency-domain boundary value problems.

## Research Contributions

I implemented a mixed finite-element Stokes solver (MSS)
in the time domain to establish a controlled benchmark
for the proposed spectral formulation.

The implementation incorporated:

- Mixed quadratic-linear shape functions for velocity
  and pressure, respectively.
- Second-order implicit generalized-alpha time integration.
- Parallel finite-element discretization.
- GMRES for solving the resulting linear systems.

By employing the same spatial discretization as the
spectral solver, MSS enabled a direct assessment of the
influence of temporal discretization on numerical accuracy
and computational efficiency.

## Key Findings

For the benchmark case of three-dimensional oscillatory
pipe flow:

- MSS reduced the numerical error by approximately 56%
  compared to the conventional RBVMS formulation.
- The spectral solver reduced computational cost by
  approximately three orders of magnitude relative to MSS.
- The independence of Fourier modes enabled a highly
  scalable computational framework.

## Research Areas

- Time-periodic flows
- Spectral methods
- Mixed finite-element methods
- Parallel computing

## Publications and Resources

C. Meng, **A. Bhattacharjee**, and M. Esmaily.

"A scalable spectral Stokes solver for simulation of
time-periodic flows in complex geometries."

*Journal of Computational Physics*, 445, 110601 (2021).

[Read the paper](https://doi.org/10.1016/j.jcp.2021.110601){: .btn .btn--primary}
