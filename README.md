# Daniel Weber

How I work on systems that have to be trustworthy.

## Principles

1. **Sim-first proving before shipping**  
   Model the world honestly, break it under controlled stress, and keep the same authority path for proof and production. Unproven behavior does not ship.

2. **Software vs physical fault classification**  
   Every fault is tagged one or the other. Software faults get a fix, re-proof, and multi-party sign-off. Physical and hardware faults are not treated as "unlikely" leftovers: the bar is **zero recurrence**.

3. **Zero-objection**  
   Anything a senior reviewer could flag (code, docs, sim, architecture, process) is a bug. Track it, close it, or waive it in writing. Handoff with known open objections is not done.

4. **Metrics from a single source of truth**  
   Numbers that matter (geometry, thresholds, capacities) live in one authoritative place. Docs and claims must follow that source; CI should catch stale or hand-typed drift.

5. **Build robust systems from the ground up**  
   Prefer clear invariants, fail-closed paths, and deletable complexity over feature accretion. Parallel work is fine when it does not fight the same seams; sequence or flag when it would.

## Example

[factory-amr-routing](https://github.com/D4N1E1W/factory-amr-routing) is one place these principles show up in practice (fleet authority and sim for magazine routing). It is an application of the approach, not the definition of it.

## Contact

GitHub: [@D4N1E1W](https://github.com/D4N1E1W)
