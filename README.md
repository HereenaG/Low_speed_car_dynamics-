# Low-Speed Ground Vehicle Dynamics for NSAID

Extending the NSAID algorithms to operate through and below
zero longitudinal velocity. Advisor: Prof. Louis Whitcomb, DSCL.

**Start with `Reference Derivations of the model.pdf`** which is main document, this document contains the two main models used in the industry and derives them.
`Lowspeed Models and methods.pdf` is the supporting reading list which has few methods that we could apply, but they do not solve the immediate issue.

## Problem

The dynamic bicycle model becomes singular as ẋ → 0. The pole is
introduced by the small-angle linearization at Rajamani Eq. 2.29,
which replaces a bounded velocity angle with an unbounded ratio.
Four of the twenty-one NSAID regressor entries are affected, all in
the C_Σ and C_Δ columns.

## Contents

- `derivations/` — Rajamani Ch. 2 worked in full; Fiala/brush tire model
- `methods/` — four candidate singularity-free formulations
- `figures/` — numerical comparisons and simulation results

## Status

- [x] Rajamani Ch. 2 derivation, kinematic through dynamic
- [x] Singularity localized to the linearization step
- [x] Taylor expansion ruled out (verified symbolically)
- [x] Literature survey from Koo & Tan DDT is the only formulation with
      published experimental validation at exactly zero speed
- [x] Four candidate methods derived
- [ ] Simulation: parameter convergence through ẋ = 0 and into reverse
- [ ] Hardware validation on the Traxxas platform


## References

Included as citations in this repo. See individual documents for full citations.
