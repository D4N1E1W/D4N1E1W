# Daniel Weber

Process engineer building **sim-first factory AMR fleet authority** — prove the plant in software before it touches the floor.

## Focus

**[factory-amr-routing](https://github.com/D4N1E1W/factory-amr-routing)** — production fleet authority + high-fidelity sim/viz for SEW-EURODRIVE AMRs moving PCB magazines from SMT end-of-line (ASYS VEGO GenS AMS) to a palletizer.

| What reviewers should see | How it is enforced |
|---------------------------|--------------------|
| Shared sim ↔ live authority | One Rust `fleet-core` world-state (invariant **I5**) |
| Honest fault handling | Every breach tagged **SOFTWARE** vs **PHYSICAL/HARDWARE** |
| Adoption-ready handoff | **Zero-objection** — flaggable issues are bugs; no known open objections |
| CI as plant gate | Property gates, chaos, overnight, soak before plant claims |

Cold-eval path in the repo README: readiness matrix → architecture → zero-objection audit → quick start + proof bins.

## Contribution stance

- Prefer proof over presentation theater; sim/UI motion **is** the plant.
- Behavior changes ship matching docs in the same PR.
- Parallel work is welcome when files do not fight — sequence or flag when they do.

## Contact

GitHub: [@D4N1E1W](https://github.com/D4N1E1W)
