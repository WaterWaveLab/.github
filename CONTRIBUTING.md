<!-- Dr. Denys Dutykh (WaterWaveLab, https://waterwavelab.org) -->

# Contributing to WaterWaveLab

Contributions that strengthen mathematical correctness, numerical precision, hardware portability, verification coverage, or documentation clarity are warmly welcome across every WaterWaveLab repository.

## Reporting bugs and numerical discrepancies

Before opening an issue, please check existing open and closed issues in the relevant repository. Include the exact Julia version, library version, scalar precision type (`Float32`, `Float64`, `Double64`, or `BigFloat`), hardware backend (CPU or GPU), a small self-contained script reproducing the issue, and the mathematical expectation alongside the observed output.

## Proposing code changes and benchmarks

Open an issue first for substantial changes so interface conventions and domain traits stay aligned across sibling libraries. Keep pull requests focused on one clear goal, avoid introducing unnecessary runtime dependencies, preserve generic scalar precision and zero-allocation hot loops where applicable, and add targeted tests that cover both the mathematical behaviour and edge cases. Do not copy or translate code from third-party libraries whose licences are incompatible with the target repository; verification comparisons against published analytical formulas or published benchmark tables are always preferred.

## Authorship, licensing, and credit

Every WaterWaveLab repository is maintained under Dr. Denys Dutykh's authorship and released under the repository's stated `LICENSE` (`MIT` for foundational infrastructure, tests, and benchmarks; `AGPL-3.0-only` with optional commercial licensing via Eudaemonic Enterprises Inc. for computational and statistical libraries). By submitting a pull request, contributors agree that their contribution may be distributed under the repository's open-source and commercial licensing terms, and every contributor is credited warmly in `CONTRIBUTORS.md` and release notes.
