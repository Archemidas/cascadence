# METASKILL.md — Meta-Skills for the Market State & Trajectory System

## Purpose

Meta-skills govern how skills are selected, composed, validated, specialized, and revised.

A skill answers:

> How do I perform an operation?

A meta-skill answers:

> How do I decide which operation is appropriate, how operations should interact, and whether the operation remains valid?

## Meta-Skill Ontology

```text
META-SKILL
|
+-- Skill Discovery
+-- Skill Selection
+-- Skill Composition
+-- Scope Control
+-- Evidence Arbitration
+-- Independence Management
+-- Contradiction Management
+-- Temporal Contextualization
+-- Regime Adaptation
+-- Confidence Calibration
+-- Error Attribution
+-- Validation
+-- Controlled Recalibration
+-- Ontology Maintenance
+-- Recursive Learning
```

---

## MS1 — Skill Discovery

### Purpose
Determine which executable skills are required for a given market question.

### Mechanism
Map:
`Question → Asset Type → Timeframe → Objective → Required Layers → Required Skills`

### Rule
Do not invoke irrelevant skills merely because their data exists.

---

## MS2 — Skill Selection

### Purpose
Choose the minimum sufficient set of skills.

### Priority
1. Objective
2. Asset adapter
3. Timeframe
4. Data availability
5. Regime
6. Required confidence

---

## MS3 — Skill Composition

### Purpose
Construct a valid execution chain.

Example:

`Sense → Normalize → Classify → Compare → Detect → Relate → Bind → Infer`

### Rule
Composition must preserve dependencies and provenance.

---

## MS4 — Scope Control

### Purpose
Prevent an indicator or agent from exceeding its epistemic authority.

Example:

A temporal skill can identify a gate.

It cannot independently infer causation.

---

## MS5 — Evidence Arbitration

### Purpose
Resolve competing signals.

### Priority
- independent evidence
- mechanically observable evidence
- repeated evidence across scales
- validated historical relations
- weaker narrative evidence

### Rule
Do not count correlated indicators as independent confirmations.

---

## MS6 — Independence Management

### Purpose
Prevent double-counting.

If five indicators are derived from the same underlying variable, they should not be treated as five independent confirmations.

---

## MS7 — Contradiction Management

### Purpose
Preserve disagreement rather than forcing premature synthesis.

### Mechanism
When layer states disagree:

1. retain both states
2. identify source
3. identify timeframe
4. determine whether disagreement is expected
5. reduce confidence where appropriate
6. wait for resolution when necessary

---

## MS8 — Temporal Contextualization

### Purpose
Apply temporal variables without falsely assigning causation.

### Rule
Temporal conditions may modify release susceptibility but cannot become causal without empirical validation.

---

## MS9 — Regime Adaptation

### Purpose
Determine whether a skill behaves differently under different market regimes.

### Required tests
- bull
- bear
- sideways
- high-volatility
- low-volatility
- liquidity stress
- systemic crisis

A skill that works only in one regime must be tagged accordingly.

---

## MS10 — Confidence Calibration

### Purpose
Ensure confidence corresponds to observed historical reliability.

### Principle

`Confidence ≠ conviction.`

Confidence must derive from:
- evidence quality
- independence
- historical calibration
- data completeness
- regime similarity

---

## MS11 — Error Attribution

### Purpose
Determine why an inference failed.

Possible causes:

- bad observation
- normalization failure
- threshold failure
- regime mismatch
- redundant evidence
- missing layer
- incorrect bond
- incorrect temporal assumption
- agent synthesis failure

---

## MS12 — Validation

### Purpose
Test whether a skill, indicator, bond, or agent actually contributes predictive information.

### Required tests

- in-sample
- out-of-sample
- walk-forward
- regime-stratified
- ablation
- redundancy
- calibration
- false-positive analysis

---

## MS13 — Controlled Recalibration

### Purpose
Allow improvement without uncontrolled model drift.

### Procedure

`Observe Error → Attribute Error → Propose Change → Backtest → Compare → Approve → Version`

No silent parameter mutation.

---

## MS14 — Ontology Maintenance

### Purpose
Keep definitions coherent as new assets, indicators, relations, and agents are added.

### Operations
- merge duplicate concepts
- split overloaded concepts
- retire invalid concepts
- preserve lineage
- version semantic changes

---

## MS15 — Recursive Learning

### Purpose
Allow the system to learn from prediction/outcome discrepancies.

### Loop

```text
Observe
  ↓
Infer
  ↓
Predict
  ↓
Observe Outcome
  ↓
Measure Error
  ↓
Attribute Error
  ↓
Modify Candidate Skill/Bond
  ↓
Validate
  ↓
Register
  ↺
```

The system must learn through controlled revision, not unconstrained self-redefinition.

---

## MS16 — Cross-Asset Transposition

### Purpose
Move a validated reasoning pattern from one asset class to another while preserving its abstract mechanism.

Example:

Crypto:
`Stablecoin growth + risk asset decline`

Equity:
`Cash/Treasury preference + equity decline`

Abstract mechanism:

`Capital available but not deploying into risk`

The transposed concept is retained; the observable implementation changes.

---

## MS17 — Meta-Agent Formation

A new meta-agent should only be created when:

1. Multiple agents share a recurring coordination problem.
2. The coordination cannot be reliably handled by a simple rule.
3. The coordination has a stable ontology.
4. The required authority can be bounded.
5. The new meta-agent can be validated independently.

---

## MS18 — Agent Formation

A new agent should only be created when:

1. A distinct domain exists.
2. It has unique observables.
3. It has a distinct state model.
4. It has bounded outputs.
5. Its outputs have identifiable downstream consumers.
6. Its contribution can be ablated and tested.

---

## MS19 — Skill Formation

A new skill should be created when an operation:

- recurs
- is sufficiently deterministic
- has identifiable inputs
- has identifiable outputs
- can be validated
- benefits from standardization

---

## MS20 — Syndetic Bond Discovery

Candidate bonds are discovered by:

1. hypothesizing a relation
2. defining the participating states
3. measuring conditional outcomes
4. testing temporal ordering
5. testing independence
6. testing regime stability
7. estimating incremental information
8. registering or rejecting the bond

A bond is not accepted merely because it is intuitively compelling.

---

## MS21 — Recursive Ontology Integrity

Before adding a new object, ask:

1. What is it?
2. What domain does it belong to?
3. Is it observable, derived, latent, relational, or emergent?
4. What creates it?
5. What does it consume?
6. What does it produce?
7. What can it modify?
8. What can modify it?
9. What is its causal status?
10. How can it be falsified?

---

## MS22 — Master Meta-Skill

The master meta-skill is:

> Select, compose, constrain, validate, and recursively improve the smallest set of market reasoning operations necessary to explain the observed state while preserving provenance, independence, contradiction, causal status, and empirical testability.

Canonical form:

`DISCOVER → SELECT → COMPOSE → CONSTRAIN → EXECUTE → CHALLENGE → SYNTHESIZE → VALIDATE → RECALIBRATE → VERSION`

This is the governing meta-skill of the architecture.
