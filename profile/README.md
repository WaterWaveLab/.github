<!-- Dr. Denys Dutykh (WaterWaveLab, https://waterwavelab.org) -->

<a href="https://waterwavelab.org/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./sea-dark.svg">
    <img alt="Verified nonlinear water-wave computation in Julia: a section through Gerstner's wave, with the circles of its particles" src="./sea-light.svg" width="100%">
  </picture>
</a>

# WaterWaveLab

WaterWaveLab is an independent scientific software initiative authored by [Dr. Denys Dutykh](https://www.denys-dutykh.com/), devoted to verified, hardware-portable, arbitrary-precision Julia libraries for nonlinear water-wave theory, numerical wave tanks, coastal and tsunami hydrodynamics, and statistical oceanography. Every component grows out of active mathematical research and aims to unite rigorous formulations, clean modular interfaces, and reproducible numerical evidence under one coherent roof. Twelve libraries are currently released and install on Julia 1.10 or later through the [WaterWaveLab Julia registry](https://github.com/WaterWaveLab/WaterWaveRegistry): the three `MIT` foundation libraries ([WaterWaveBase.jl](https://github.com/WaterWaveLab/WaterWaveBase.jl) `0.1.2`, [WaterWaveTestSuite.jl](https://github.com/WaterWaveLab/WaterWaveTestSuite.jl) `0.1.2`, and [WaterWaveBenchmarks.jl](https://github.com/WaterWaveLab/WaterWaveBenchmarks.jl) `0.1.4`) and nine `AGPL-3.0-only` scientific libraries ([WaveTimeSteppers.jl](https://github.com/WaterWaveLab/WaveTimeSteppers.jl) `0.3.1`, [ApproximatingSplines.jl](https://github.com/WaterWaveLab/ApproximatingSplines.jl) `0.1.1`, [WaveTurbulence.jl](https://github.com/WaterWaveLab/WaveTurbulence.jl) `0.1.1`, [WaveEnvelopes.jl](https://github.com/WaterWaveLab/WaveEnvelopes.jl) `0.1.1`, [ClamondGrue.jl](https://github.com/WaterWaveLab/ClamondGrue.jl) `0.1.1`, [WaveContinuation.jl](https://github.com/WaterWaveLab/WaveContinuation.jl) `0.1.1`, [HighOrderSpectral.jl](https://github.com/WaterWaveLab/HighOrderSpectral.jl) `0.1.1`, [ConformalWaterWaves.jl](https://github.com/WaterWaveLab/ConformalWaterWaves.jl) `0.1.1`, and [DispersiveWaterWaves.jl](https://github.com/WaterWaveLab/DispersiveWaterWaves.jl) `0.1.0`).

The sea above is Gerstner's wave of 1802, an exact rotational solution of the Euler equations, shown in real time for a wavelength of 100 m, a height of 14 m, and a period of 8 s. Every particle of water turns on a circle, half as large with each ninth of a wavelength in depth, and each band of colour is bounded by lines of equal particle speed.

## Governing equations

For irrotational flow, the common grammar of the libraries starts from the Euler equations with a free surface in the Hamiltonian form of Zakharov, Craig, and Sulem, with the `z` axis pointing upward, the still water level at `z = 0`, and a flat bed at `z = −d`:

```text
∂_t η =  δℋ / δψ =  G(η) ψ
∂_t ψ = −δℋ / δη = −g η − ½ |∇ψ|² + ½ (G(η) ψ + ∇η · ∇ψ)² / (1 + |∇η|²)

ℋ[η, ψ] = ½ ∫ (ψ G(η) ψ + g η²) dx ⩾ 0
```

Here `η` is the elevation of the free surface, `ψ` the velocity potential on it, `G(η)` the Dirichlet–Neumann operator, which turns `ψ` into the rate `∂_t η` at which the surface rises, `ℋ` the Hamiltonian, and `g` the acceleration of gravity. Over an uneven or moving bed the depth of the still water is `d(x, y, t)`, and the total depth of the water is `H(x, y, t) = d + η`.

## Design principles

Every library follows the six principles of the [website](https://waterwavelab.org/#pillars). A unified mathematical grammar of sign conventions, domains, and free-surface representations lets analytical reference solutions and evolution solvers work together across regimes. Kernels written once over a generic number type run natively on CPUs, on GPUs, and in extended precision (`Float32`, `Float64`, `Double64`, and `BigFloat`). Rigorous mathematical verification comes before every release, with automated checks of conservation, time reversal, exact solutions, deterministic arithmetic, and agreement between CPU and GPU. Technical manuals, searchable online documentation, and clean interchange formats keep every result reproducible. Every library owns one coherent mathematical problem, a lean set of dependencies, and one self-contained manual, and the libraries build upward in layers, all on one shared mathematical foundation. Finally, every library, document, and page is native to people and to AI agents: before a release, one of each, both new to the library, compute a known wave from its public page alone. An agent may begin with [llms.txt](https://waterwavelab.org/llms.txt).

## Authorship, licensing, and support

Every WaterWaveLab library is authored independently by [Dr. Denys Dutykh](https://www.denys-dutykh.com/), with collaborators and community members acknowledged warmly in each repository's `CONTRIBUTORS.md` and technical documentation. Shared foundational infrastructure and verification suites are released under the permissive `MIT` licence. Scientific solvers and statistical libraries are released free of charge for academic, educational, open-source, and non-commercial research under `AGPL-3.0-only`; organizations requiring proprietary commercial use without copyleft obligations may request a Commercial Licence handled through [Eudaemonic Enterprises Inc.](https://www.eudaemonic-enterprises.com/) via `licensing@waterwavelab.org`. Voluntary community donations sustaining open documentation and maintenance follow the transparent academic model of [LibrePrints.org](https://libreprints.org/).

## Portal and contact

The portal is live at [waterwavelab.org](https://waterwavelab.org/), hosting searchable [documentation and printable PDF manuals](https://waterwavelab.org/docs/), step-by-step [worked tutorials](https://waterwavelab.org/tutorials/), a catalogue of [wave models and their equations](https://waterwavelab.org/models/), and [release announcements](https://waterwavelab.org/news/). Bug reports and technical issues are best submitted through the GitHub issue tracker of the corresponding repository. General academic inquiries and research collaborations may be directed to `contact@waterwavelab.org`, voluntary support and grant inquiries to `support@waterwavelab.org`, and commercial licensing inquiries to `licensing@waterwavelab.org`.
