<!-- Dr. Denys Dutykh (WaterWaveLab, https://waterwavelab.org) -->

# WaterWaveLab

WaterWaveLab is an independent academic research initiative authored by [Dr. Denys Dutykh](https://www.denys-dutykh.com/), devoted to verified, hardware-portable, arbitrary-precision Julia libraries for nonlinear water-wave theory, numerical wave tanks, coastal and tsunami hydrodynamics, and statistical oceanography. Every component grows out of active mathematical research and aims to unite rigorous formulations, clean modular interfaces, and reproducible numerical evidence under one coherent roof.

```text
Zakharov–Craig–Sulem Hamiltonian formulation (z = 0 still-water datum, bed z = −h):

  ∂_t η =  δH / δψ =  G(η) ψ
  ∂_t ψ = −δH / δη = −g η − ½ |∇ψ|² + ½ (G(η) ψ + ∇η · ∇ψ)² / (1 + |∇η|²)
```

## Guiding principles

Every library released under WaterWaveLab is designed around four commitments. First, the mathematics comes before implementation: governing equations, boundary conditions, conservation laws, and exact analytical limits are stated explicitly and verified systematically. Second, numerical kernels are written generically over floating-point precision (`Float32`, `Float64`, `Double64`, and `BigFloat`) and hardware target (multi-threaded CPUs and vendor-agnostic GPUs) without locking users into one precision or vendor stack. Third, shared domain traits, time integrators, and verification suites keep independent solvers mutually consistent and composable. Fourth, clear documentation, compact terminal output, and structured reference files make every repository straightforward to inspect for both human researchers and automated research tools.

## Authorship, licensing, and support

Every WaterWaveLab library is authored independently by [Dr. Denys Dutykh](https://www.denys-dutykh.com/), with collaborators and community members acknowledged warmly in each repository's `CONTRIBUTORS.md` and technical documentation. Shared foundational infrastructure and verification suites are released under the permissive `MIT` licence. Scientific solvers and statistical libraries are released free of charge for academic, educational, open-source, and non-commercial research under `AGPL-3.0-only`; organizations requiring proprietary commercial use without copyleft obligations may request a Commercial Licence handled through [Eudaemonic Enterprises Inc.](https://www.eudaemonic-enterprises.com/) via `licensing@waterwavelab.org`. Voluntary community donations sustaining open documentation and maintenance follow the transparent academic model of [LibrePrints.org](https://libreprints.org/).

## Portal and contact

The launch preview and future unified documentation portal live at [waterwavelab.org](https://waterwavelab.org/). General academic inquiries may be directed to `contact@waterwavelab.org`, voluntary support and grant inquiries to `support@waterwavelab.org`, and commercial licensing inquiries to `licensing@waterwavelab.org`.
