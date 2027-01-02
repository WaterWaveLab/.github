<!-- Dr. Denys Dutykh (WaterWaveLab, https://waterwavelab.org) -->

<a href="https://waterwavelab.org/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./sea-dark.svg">
    <img alt="Verified nonlinear water-wave computation in Julia: a section through Gerstner's wave, with the circles of its particles" src="./sea-light.svg" width="100%">
  </picture>
</a>

# WaterWaveLab

WaterWaveLab is a family of open-source Julia libraries for water waves, from ripples to tsunamis. Every library is tested against exact solutions wherever they exist, and derives its mathematics in a manual to read or print. It is an independent project by [Dr. Denys Dutykh](https://www.denys-dutykh.com/). Already released are 38 libraries with 194 worked tutorials, and many more are in development.

## Which wave would you like to compute?

| A family of questions | The libraries that answer them |
|---|---|
| **Waves of permanent form.** What shape can a wave keep as it travels? | [SteadyWaterWaves](https://github.com/WaterWaveLab/SteadyWaterWaves.jl), [Babenko](https://github.com/WaterWaveLab/Babenko.jl), [InternalWaveKinematics](https://github.com/WaterWaveLab/InternalWaveKinematics.jl) |
| **Waves in motion.** How does a wave travel, steepen and break? | [HighOrderSpectral](https://github.com/WaterWaveLab/HighOrderSpectral.jl), [ClamondGrue](https://github.com/WaterWaveLab/ClamondGrue.jl), [ConformalWaterWaves](https://github.com/WaterWaveLab/ConformalWaterWaves.jl), [WaterWaveBEM](https://github.com/WaterWaveLab/WaterWaveBEM.jl), [WaveEnvelopes](https://github.com/WaterWaveLab/WaveEnvelopes.jl), [DispersiveHydrodynamics](https://github.com/WaterWaveLab/DispersiveHydrodynamics.jl), [ShipWaves](https://github.com/WaterWaveLab/ShipWaves.jl) |
| **From the earthquake to the shore.** How is a tsunami born, and how far does it climb? | [TsunamiSources](https://github.com/WaterWaveLab/TsunamiSources.jl), [WaterWaveOptics](https://github.com/WaterWaveLab/WaterWaveOptics.jl), [SphericalWaterWaves](https://github.com/WaterWaveLab/SphericalWaterWaves.jl), [DispersiveWaterWaves](https://github.com/WaterWaveLab/DispersiveWaterWaves.jl), [WaveRunup](https://github.com/WaterWaveLab/WaveRunup.jl), [HarbourWaves](https://github.com/WaterWaveLab/HarbourWaves.jl), [TsunamiHazard](https://github.com/WaterWaveLab/TsunamiHazard.jl) |
| **Irregular seas and measurements.** What does a record of the sea tell? | [WaveStatistics](https://github.com/WaterWaveLab/WaveStatistics.jl), [WaveTurbulence](https://github.com/WaterWaveLab/WaveTurbulence.jl), [ApproximatingSplines](https://github.com/WaterWaveLab/ApproximatingSplines.jl), [SolitonGases](https://github.com/WaterWaveLab/SolitonGases.jl), [WaveAction](https://github.com/WaterWaveLab/WaveAction.jl), [WaveKinetics](https://github.com/WaterWaveLab/WaveKinetics.jl), [WaveUncertainty](https://github.com/WaterWaveLab/WaveUncertainty.jl), [WaveInversion](https://github.com/WaterWaveLab/WaveInversion.jl) |
| **Stability, bifurcations and chaos.** Which waves survive, and where do new ones appear? | [WaveStability](https://github.com/WaterWaveLab/WaveStability.jl), [MaslovEvans](https://github.com/WaterWaveLab/MaslovEvans.jl), [WaveContinuation](https://github.com/WaterWaveLab/WaveContinuation.jl), [WaveBifurcations](https://github.com/WaterWaveLab/WaveBifurcations.jl), [WaveOrbits](https://github.com/WaterWaveLab/WaveOrbits.jl), [ContinuationManifolds](https://github.com/WaterWaveLab/ContinuationManifolds.jl), [UnstablePeriodicOrbits](https://github.com/WaterWaveLab/UnstablePeriodicOrbits.jl), [LyapunovDynamics](https://github.com/WaterWaveLab/LyapunovDynamics.jl) |
| **Shared foundations.** What do all these computations have in common? | [WaterWaveBase](https://github.com/WaterWaveLab/WaterWaveBase.jl), [WaveTimeSteppers](https://github.com/WaterWaveLab/WaveTimeSteppers.jl), [VariationalWaves](https://github.com/WaterWaveLab/VariationalWaves.jl), [WaterWaveTestSuite](https://github.com/WaterWaveLab/WaterWaveTestSuite.jl), [WaterWaveBenchmarks](https://github.com/WaterWaveLab/WaterWaveBenchmarks.jl) |

The [documentation](https://waterwavelab.org/docs/) of every library can be searched online and printed as a manual, the [tutorials](https://waterwavelab.org/tutorials/) lead through its first computations, and one page compares the equations of [all the models](https://waterwavelab.org/models/).

## Your first wave

The libraries need Julia 1.10 or later. The first block is needed once: it adds the [registry of the project](https://github.com/WaterWaveLab/WaterWaveRegistry) to your Julia and installs one library.

```julia
using Pkg
Pkg.Registry.add("General")
Pkg.Registry.add(Pkg.RegistrySpec(
  url="https://github.com/WaterWaveLab/WaterWaveRegistry.git"))
Pkg.add("SteadyWaterWaves")
```

```julia
using SteadyWaterWaves
wave = ssgw(Inf, 0.44)  # infinite depth, steepness 0.44
wave.speed              # 1.092587168896583
```

This steady wave on deep water has 99 per cent of the greatest steepness that a wave of permanent form can reach, and it travels 9.3 per cent faster than a small wave of the same length. The method is that of [Clamond and Dutykh (2018)](https://doi.org/10.1017/jfm.2018.208).

## The equations they share

For irrotational flow, the libraries start from the Euler equations with a free surface, in the Hamiltonian form of Zakharov (1968) and of Craig and Sulem (1993), with the `z` axis pointing upward, the still water level at `z = 0`, and a flat bed at `z = −d`:

```text
∂_t η =  δℋ / δψ =  G(η) ψ
∂_t ψ = −δℋ / δη = −g η − ½ |∇ψ|² + ½ (G(η) ψ + ∇η · ∇ψ)² / (1 + |∇η|²)

ℋ[η, ψ] = ½ ∫ (ψ G(η) ψ + g η²) dx ⩾ 0
```

Here `η` is the elevation of the free surface, `ψ` the velocity potential on it, `G(η)` the Dirichlet–Neumann operator, which turns `ψ` into the rate `∂_t η` at which the surface rises, `ℋ` the Hamiltonian, and `g` the acceleration of gravity. Over an uneven or moving bed the depth of the still water is `d(x, y, t)`, and the total depth of the water is `H(x, y, t) = d + η`. The same signs and the same names hold in every library, so that a wave computed by one can be handed to another.

The sea above is Gerstner's wave of 1802, an exact rotational solution of the Euler equations, shown in real time for a wavelength of 100 m, a height of 14 m and a period of 8 s. Every particle of water turns on a circle, half as large with each ninth of a wavelength in depth, and each band of colour is bounded by lines of equal particle speed.

## Licences and contact

The three shared libraries WaterWaveBase, WaterWaveTestSuite and WaterWaveBenchmarks carry the `MIT` licence. The others are free software under the GNU AGPL version 3 (`AGPL-3.0-only`), for research, teaching and industry alike: whoever distributes a program built on them, or offers one as an online service, shares its source under the same licence. A company that keeps its code closed can obtain a commercial licence from [Eudaemonic Enterprises Inc.](https://www.eudaemonic-enterprises.com/) at `licensing@waterwavelab.org`.

Questions, test cases and ideas are welcome at `contact@waterwavelab.org`, and a fault is best reported in the repository of its library. Those who helped are thanked in the file `CONTRIBUTORS.md` of each repository. An AI agent may begin with [llms.txt](https://waterwavelab.org/llms.txt).
