# SKILL.md — Market State & Trajectory Inference Skills

## Purpose

This file defines executable skills for agents operating inside the Universal Market State & Trajectory Inference Architecture.

A skill is an bounded operation that transforms observations, states, relations, or outcomes.

## Skill Contract

Every skill must define:

- `name`
- `purpose`
- `inputs`
- `preconditions`
- `procedure`
- `outputs`
- `confidence`
- `failure_conditions`
- `causal_status`
- `validation_method`
- `downstream_consumers`

## Core Skill Sequence

`SENSE → NORMALIZE → CLASSIFY → COMPARE → DETECT → RELATE → BIND → INFER → CHALLENGE → SYNTHESIZE → ESTIMATE → VALIDATE → UPDATE`

## S1 — Sense

### Purpose
Acquire the observable variables required by the relevant asset adapter.

### Inputs
Price, volume, liquidity, leverage, volatility, capital, flow, sentiment, temporal and cross-market data.

### Output
Timestamped raw observations.

### Rule
Never infer a state during acquisition.

---

## S2 — Normalize

### Purpose
Convert heterogeneous observations into comparable features.

### Operations
- ratios
- percentiles
- z-scores
- rolling statistics
- relative performance
- regime-relative normalization

### Rule
Normalization must preserve time ordering and reference-universe identity.

---

## S3 — Classify

### Purpose
Map normalized features into explicit states.

### Example
`OI percentile = 91 → Leverage = Extreme`

### Rule
Thresholds must be versioned and backtestable.

---

## S4 — Compare

### Purpose
Compare an asset with:
- its own history
- peer assets
- sector
- market
- cross-market references

### Output
Relative state.

---

## S5 — Detect

### Purpose
Identify transitions, divergences, breaks, compression, expansion, and abnormal conditions.

### Examples
- structural break
- liquidity deterioration
- leader failure
- volatility expansion
- sentiment/price divergence

---

## S6 — Relate

### Purpose
Identify potentially meaningful relationships among states.

### Rule
A relation is not automatically causal.

---

## S7 — Bind

### Purpose
Instantiate a validated syndetic bond.

### Example
`Leverage Elevated + Liquidity Fragile → Forced-Unwind Potential`

### Output
A typed bond with confidence and causal status.

---

## S8 — Infer

### Purpose
Derive a higher-order state from validated inputs and bonds.

### Outputs
- regime
- fragility
- trajectory tendency
- viability state

---

## S9 — Challenge

### Purpose
Search for contradictory evidence.

### Required behavior
Every high-confidence synthesis should be tested for:
- contradictory layers
- missing data
- correlated evidence counted twice
- unstable thresholds
- regime mismatch

---

## S10 — Synthesize

### Purpose
Combine independent layer states into an auditable market state object.

### Rule
The synthesis must retain its evidence graph.

---

## S11 — Estimate Trajectory

### Purpose
Estimate direction, magnitude, persistence, confidence, and path risk.

### Rule
Trajectory is not an exact price forecast.

### Required output
A multidimensional state rather than a single score.

---

## S12 — Estimate Discontinuity

### Purpose
Determine whether stored pressure and a release mechanism have aligned.

### States
- Dormant
- Armed
- Critical
- Release
- Aftermath

---

## S13 — Estimate Viability

### Purpose
Determine whether the underlying asset/system remains viable independently of short-term market trajectory.

---

## S14 — Validate

### Purpose
Compare predictions and inferred states against subsequent observations.

### Metrics
Depending on task:
- classification accuracy
- precision/recall
- calibration
- false-positive rate
- false-negative rate
- regime persistence
- event lead time
- trajectory error
- drawdown avoidance
- Brier score for probabilistic states

---

## S15 — Update

### Purpose
Perform controlled recalibration.

### Permitted updates
- threshold adjustment
- relation strength
- confidence calibration
- feature relevance
- agent weighting

### Prohibited
Unlogged self-modification.

---

## Indicator Construction Skill

For every new indicator:

1. Identify observable.
2. Identify domain.
3. Define transformation.
4. Normalize against appropriate history/reference.
5. Define state space.
6. Define threshold.
7. Define causal status.
8. Define dependencies.
9. Define downstream consumers.
10. Backtest.
11. Test redundancy.
12. Test false positives.
13. Register version.

---

## Syndetic Bond Construction Skill

For every candidate bond:

1. Identify participants.
2. Define relationship.
3. Establish temporal ordering if applicable.
4. Test conditional association.
5. Test independence/redundancy.
6. Test across regimes.
7. Assign confidence.
8. Assign causal status.
9. Register the bond.
10. Monitor degradation.

---

## Agent Skill-Boundary Rule

An agent may only:

- consume declared inputs
- execute declared skills
- produce declared outputs
- exercise declared authority

An agent cannot silently change another agent's ontology, thresholds, or authority.

---

## Audit Rule

Every material inference must be traceable to:

`raw observation → feature → indicator → state → bond → inference → decision`

This is the minimum provenance chain.
