---
permalink: /research/
title: "Research"
layout: single
author_profile: true
---

<style>
  .research-list {
    margin-top: 10px;
  }

  .research-card {
    display: grid;
    grid-template-columns: minmax(0, 32%) minmax(0, 1fr);
    align-items: start;
    gap: 24px;
    padding: 22px 0;
    border-bottom: 1px solid #e5e5e5;
  }

  .research-card:last-child {
    border-bottom: none;
  }

  .research-thumbnail {
    min-width: 0;
    text-align: center;
  }

  .research-thumbnail > a {
    display: flex;
    align-items: center;
    justify-content: center;
    height: 160px;
  }

  .research-thumbnail img {
    display: block;
    width: 100%;
    height: 160px;
    object-fit: contain;
    border-radius: 4px;
    margin: 0 auto;
  }

  .research-content {
    min-width: 0;
  }

  .research-content h3 {
    font-size: 0.95em;
    font-weight: 600;
    line-height: 1.35;
    margin: 0 0 8px 0;
  }

  .research-content h3 a {
    text-decoration: none;
  }

  .research-content h3 a:hover {
    text-decoration: underline;
  }

  .research-content p {
    font-size: 0.85em;
    line-height: 1.5;
    margin: 0 0 8px 0;
  }

  .research-content p:last-child {
    margin-bottom: 0;
  }

  .research-content .research-meta {
    font-size: 0.72em;
    font-style: italic;
    color: #666;
    line-height: 1.5;
  }

  .research-thumbnail .image-credit {
    font-size: 0.55em;
    line-height: 1.4;
    text-align: center;
    margin: 5px 0 0 0;
  }

  .research-equation {
    display: flex;
    align-items: center;
    justify-content: center;
    min-height: 160px;
    font-size: 0.70em;
    background: transparent;
    text-align: center;
    overflow-x: auto;
  }

  @media screen and (max-width: 700px) {
    .research-card {
      grid-template-columns: minmax(0, 1fr);
      gap: 12px;
      padding: 20px 0;
    }

    .research-thumbnail {
      width: 100%;
      max-width: 280px;
      margin: 0 auto;
    }

    .research-content h3 {
      font-size: 1em;
    }

    .research-thumbnail img {
      height: 160px;
    }

    .research-equation {
      font-size: 0.85em;
    }
  }
</style>

My research lies at the intersection of scientific machine learning,
computational physics, and multiscale modeling, with a particular
focus on turbulent multiphase flows.

## Ph.D. Research — Georgia Tech (2024–Present)

<div class="research-list">

  <div class="research-card">
    <div class="research-thumbnail">
      <a href="{{ '/research/interfacial-area/' | relative_url }}">
        <img src="{{ '/assets/images/interfacial_thumbnail.png' | relative_url }}"
             alt="Physics-Informed Machine Learning">
      </a>
    </div>
    <div class="research-content">
      <h3>
        <a href="{{ '/research/interfacial-area/' | relative_url }}">
          Physics-Informed Machine Learning for Multiphase Turbulent Flows
        </a>
      </h3>
      <p>
        Fractal-based physical constraints for learning unresolved
        interfacial structures in multiphase turbulence.
      </p>
      <p class="research-meta">
        Physical Review Fluids — Under Review, 2026
      </p>
    </div>
  </div>

  <div class="research-card">
    <div class="research-thumbnail">
      <a href="{{ '/research/mflowdb/' | relative_url }}">
        <img src="{{ '/assets/images/mflowdb_thumbnail.png' | relative_url }}"
             alt="MFlowDB">
      </a>
    </div>
    <div class="research-content">
      <h3>
        <a href="{{ '/research/mflowdb/' | relative_url }}">
          MFlowDB: A High-Fidelity Multi-Regime Database for Multiphase Flows
        </a>
      </h3>
      <p>
        An 80 TB scientific database spanning over 10,000 realizations
        and 80,000 snapshots for multiphase flow research and
        scientific machine learning.
      </p>
      <p class="research-meta">
        Database Development — Ongoing
      </p>
    </div>
  </div>

  <div class="research-card">
    <div class="research-thumbnail">
      <div class="research-equation">
        \[
        \begin{aligned}
        \frac{\partial\mathbf{u}}{\partial t}
        +(\mathbf{u}\cdot\nabla)\mathbf{u}
        &=-\frac{\nabla p}{\rho}\\
        &\quad+\nu\nabla^2\mathbf{u}\\
        &\quad+\gamma\kappa\nabla\phi
        \end{aligned}
        \]
      </div>
    </div>
    <div class="research-content">
      <h3>
        <a href="{{ '/research/spider/' | relative_url }}">
          Data-Driven Physics Discovery in Multiphase Turbulence
        </a>
      </h3>
      <p>
        Physics-constrained sparse regression for discovering
        interpretable governing equations directly from
        incompressible two-phase turbulent flow data.
      </p>
      <p class="research-meta">
        Ongoing Research
      </p>
    </div>
  </div>

  <div class="research-card">
    <div class="research-thumbnail">
      <a href="{{ '/research/ddi/' | relative_url }}">
        <img src="{{ '/assets/images/ddi_thumbnail.jpg' | relative_url }}"
             alt="Double-Diffusive Instability">
      </a>
    </div>
    <div class="research-content">
      <h3>
        <a href="{{ '/research/ddi/' | relative_url }}">
          Computational Investigation of Double-Diffusive Instability
        </a>
      </h3>
      <p>
        High-resolution direct numerical simulations of
        double-diffusive convection, experimental validation,
        and physical analysis of finger growth and scalar transport.
      </p>
      <p class="research-meta">
        Journal of Fluid Mechanics — Accepted, 2026
      </p>
    </div>
  </div>

</div>

## Previous Academic Research

Research conducted at Cornell University, Université Laval,
and IIT Kharagpur, focusing on numerical methods,
turbulence, hydrodynamic instabilities, and interfacial
fluid mechanics.

<div class="research-list">

  <div class="research-card">
    <div class="research-thumbnail">
      <a href="{{ '/research/stokes-solver/' | relative_url }}">
        <img src="{{ '/assets/images/stokes_thumbnail.png' | relative_url }}"
             alt="Spectral Stokes Solver">
      </a>
    </div>
    <div class="research-content">
      <h3>
        <a href="{{ '/research/stokes-solver/' | relative_url }}">
          Scalable Spectral Stokes Solver for Time-Periodic Flows
        </a>
      </h3>
      <p>
        Mixed finite-element formulations and scalable spectral
        methods for computationally efficient simulations of
        unsteady flows in complex geometries.
      </p>
      <p class="research-meta">
        Cornell University |
        <a href="https://doi.org/10.1016/j.jcp.2021.110601">
          Journal of Computational Physics, 2021
        </a>
      </p>
    </div>
  </div>

  <div class="research-card">
    <div class="research-thumbnail">
      <a href="{{ '/research/particle-clustering/' | relative_url }}">
        <img src="{{ '/assets/images/particle_thumbnail.png' | relative_url }}"
             alt="Inertial Particle Clustering">
      </a>
    </div>
    <div class="research-content">
      <h3>
        <a href="{{ '/research/particle-clustering/' | relative_url }}">
          Dynamics of Finite-Density Inertial Particles in Turbulence
        </a>
      </h3>
      <p>
        Analytical and numerical investigation of inertial particle
        clustering and dispersion using dynamical systems theory
        and Lyapunov exponents.
      </p>
      <p class="research-meta">
        Cornell University | Master's Thesis, 2021
      </p>
    </div>
  </div>

  <div class="research-card">
    <div class="research-thumbnail">
      <a href="{{ '/research/saffman-taylor/' | relative_url }}">
        <img src="{{ '/assets/images/Viscous_fingering_instability.jpg' | relative_url }}"
             alt="Viscous Fingering in a Hele-Shaw Channel">
      </a>
      <p class="image-credit">
        Illustration:
        <a href="https://commons.wikimedia.org/wiki/File:Viscous_fingering_instability.jpg">
          Jlaw98
        </a> /
        <a href="https://creativecommons.org/publicdomain/zero/1.0/">
          CC0
        </a>
      </p>
    </div>
    <div class="research-content">
      <h3>
        <a href="{{ '/research/saffman-taylor/' | relative_url }}">
          Saffman–Taylor Instability in Viscoplastic Fluids
        </a>
      </h3>
      <p>
        Experimental investigation of viscous fingering
        in yield-stress fluids through approximately 600
        experiments and quantitative image analysis.
      </p>
      <p class="research-meta">
        Université Laval, Canada | Summer 2018
      </p>
    </div>
  </div>

  <div class="research-card">
    <div class="research-thumbnail">
      <a href="{{ '/research/droplet-deformation/' | relative_url }}">
        <img src="{{ '/assets/images/droplet_thumbnail.jpg' | relative_url }}"
             alt="Surfactant-Laden Droplet Deformation">
      </a>
    </div>
    <div class="research-content">
      <h3>
        <a href="{{ '/research/droplet-deformation/' | relative_url }}">
          Interfacial Slip and Deformation of Surfactant-Laden Droplets
        </a>
      </h3>
      <p>
        Analytical modeling of surfactant-laden droplet deformation
        using asymptotic perturbation theory, investigating the
        interplay between interfacial slip, Marangoni stresses,
        and emulsion rheology.
      </p>
      <p class="research-meta">
        IIT Kharagpur |
        <a href="https://doi.org/10.1063/1.5022619">
          Physics of Fluids, 2018
        </a>
      </p>
    </div>
  </div>

</div>

## Industrial R&D and Product Development

<div class="research-list">

  <div class="research-card">
    <div class="research-thumbnail">
      <a href="{{ '/research/slb/' | relative_url }}">
        <img src="{{ '/assets/images/slb_thumbnail.png' | relative_url }}"
             alt="SLB Industrial Research and Product Development">
      </a>
    </div>
    <div class="research-content">
      <h3>
        <a href="{{ '/research/slb/' | relative_url }}">
          Mechanical Engineering and Product Development — SLB
        </a>
      </h3>
      <p>
        Industrial research and engineering in downhole flow
        control, solid-liquid separation, and chemical dispersion,
        resulting in a granted US patent, contributions to a
        commercial product, and a first-author conference paper.
      </p>
      <p class="research-meta">
        Houston, TX | 2021–2024
      </p>
      <p class="research-meta">
        <a href="https://patents.google.com/patent/US12000259B2/en">
          US Patent
        </a> |
        <a href="https://www.slb.com/products-and-services/innovating-in-oil-and-gas/completions/artificial-lift/electrical-submersible-pumps/sand-fallback-shield">
          Commercial Product
        </a> |
        <a href="https://onepetro.org/SPEATCE/proceedings-abstract/23ATCE/23ATCE/D021S014R004/535494">
          SPE ATCE 2023
        </a>
      </p>
    </div>
  </div>

</div>