# Clean Transition / Handoff Specification

## Purpose

This document transfers a market-intelligence architecture into another AI model or development environment without requiring knowledge of the originating framework names, symbolic vocabulary, or internal terminology.

The system is a recursive, evidence-preserving architecture for transforming heterogeneous observations into market states, testable trajectories, risk conditions, and controlled learning.

---

# 1. Problem Definition

Financial markets are dynamic systems in which price, liquidity, leverage, capital allocation, volatility, sentiment, time, and cross-market conditions interact.

A useful system therefore should not depend on a single indicator.

It should:

1. collect observations;
2. turn observations into comparable measurements;
3. classify measurements into states;
4. compare states across assets and time;
5. identify meaningful combinations;
6. distinguish normal movement from regime transitions;
7. estimate trajectory;
8. assess underlying viability;
9. detect discontinuity risk;
10. test conclusions against later outcomes;
11. preserve what was known at the time;
12. update future reference structures without rewriting history.

---

# 2. Fundamental Distinctions

The system must maintain these distinctions:

### Observation
Something directly measured.

### Feature
A mathematical transformation of observations.

### Indicator
A repeatable calculation intended to reveal a particular property.

### State
A classified condition of an indicator or system.

### Relation
A typed connection between objects or states.

### Composite relation
A relation whose significance emerges from multiple conditions occurring together.

### Regime
A higher-order configuration of system states.

### Trajectory
An estimate of how the current configuration is likely to evolve.

### Viability
The ability of the underlying asset or system to continue functioning and adapting.

### Discontinuity risk
The degree to which the system has accumulated conditions capable of producing abrupt repricing.

### Action condition
A formally defined condition under which a trading operation may be considered.

### Outcome
What subsequently happened.

### Error
The difference between expectation and outcome.

---

# 3. Architecture

```text
OBSERVATIONS
    ↓
FEATURES
    ↓
INDICATORS
    ↓
STATES
    ↓
RELATIONS
    ↓
COMPOSITE RELATIONS
    ↓
REGIMES
    ↓
TRAJECTORY / VIABILITY / DISCONTINUITY
    ↓
ACTION CONDITIONS
    ↓
EXECUTION
    ↓
OUTCOME
    ↓
ERROR
    ↓
VALIDATION
    ↓
CONTROLLED UPDATE
    ↺
```

---

# 4. Universal Data Model

Every object should contain, where applicable:

```text
id
type
parent
children
inputs
outputs
relations
time
source
method
confidence
causal_status
version
provenance
validation_status
```

No object should become canonical merely because it was generated.

---

# 5. Market Domains

The system should maintain separate domains for:

- market structure
- liquidity
- leverage
- capital allocation
- volatility
- sector and asset flow
- sentiment
- temporal conditions
- cross-market conditions
- underlying viability

The domains can interact, but their identities should not be collapsed.

---

# 6. Composite Relations

A composite relation exists when several independently measured states combine to produce a higher-order condition.

Example:

```text
High leverage
+
Fragile liquidity
=
Elevated forced-unwind potential
```

Another:

```text
Strong sentiment
+
Weakening market structure
=
Belief/reality divergence
```

Another:

```text
Volatility compression
+
Fragile liquidity
+
Crowded leverage
=
Elevated discontinuity potential
```

These are hypotheses until validated.

---

# 7. Agent Architecture

A coordinating system should contain:

### Coordinator
Schedules agents and combines results.

### Domain agents
Each analyzes one domain.

### Challenge agent
Searches for contradictory evidence.

### Validation agent
Tests whether the system's relations and predictions actually work.

### Reference manager
Maintains definitions, versions, provenance, and historical knowledge.

### Execution/risk agent
Converts validated conditions into constrained trading operations.

Agents must have bounded authority.

---

# 8. Skills

Skills are repeatable operations.

Examples:

- acquire data
- normalize data
- calculate return
- calculate volatility
- measure breadth
- estimate correlation
- assess liquidity
- assess leverage
- identify capital rotation
- classify state
- detect regime
- identify divergence
- construct composite relation
- estimate trajectory
- estimate discontinuity
- assess viability
- search for contradiction
- construct backtest
- evaluate outcome
- update reference

---

# 9. Skill Fragments

A fragment is the smallest useful operation.

Examples:

```text
read_price
read_volume
calculate_return
calculate_ATR
calculate_percentile
rank_assets
count_assets_down
estimate_dispersion
read_open_interest
read_funding
detect_funding_flip
compare_asset_to_benchmark
detect_volume_spike
detect_compression
detect_expansion
measure_stablecoin_change
measure_cross_market_correlation
detect_calendar_boundary
assign_state
assign_confidence
record_provenance
register_outcome
measure_error
```

Fragments should remain unassigned until repeated use demonstrates that they deserve promotion to a formal skill.

---

# 10. Formal Operations

Formal operations include:

- identify
- distinguish
- define
- bound
- type
- measure
- normalize
- compare
- classify
- compose
- decompose
- sequence
- relate
- condition
- gate
- weight
- filter
- abstract
- specialize
- recurse
- synthesize
- challenge
- validate
- falsify
- revise
- version

---

# 11. Formation

A new object can be formed through:

- deduction
- induction
- abduction
- comparison
- composition
- decomposition
- recursion
- relation
- temporal ordering
- constraint
- repeated operation
- empirical validation
- emergence

The formation mechanism must be recorded.

---

# 12. Learning

The system must learn through:

```text
Prediction
→ Outcome
→ Error
→ Error Attribution
→ Candidate Revision
→ Backtest
→ Out-of-Sample Test
→ Approval
→ Version
```

It must never silently change the meaning of past observations.

---

# 13. Backtesting

Every actionable hypothesis must specify:

```text
trigger
filter
entry
hold
target
exit
risk
benchmark
transaction costs
slippage
evaluation period
```

Results must be evaluated separately for:

- predictive accuracy
- calibration
- risk
- drawdown
- execution utility

---

# 14. Discontinuity Detection

The system should distinguish:

`Normal → Armed → Critical → Release → Aftermath`

A discontinuity condition requires both:

1. stored pressure;
2. a plausible release mechanism.

Examples of pressure:

- crowded leverage
- compressed volatility
- correlated positioning
- declining liquidity

Examples of release mechanisms:

- liquidation cascade
- liquidity withdrawal
- funding reversal
- broad correlation spike
- cross-market shock

Time may modify susceptibility but should not automatically be considered causal.

---

# 15. Trajectory

Trajectory should remain multidimensional:

```text
direction
magnitude
persistence
confidence
path_risk
```

Do not reduce trajectory to one number unless a downstream application explicitly requires it.

---

# 16. Viability

Viability is separate from price direction.

For a company, evaluate:

- financial resilience
- cash flow
- capital access
- competitive position
- governance
- valuation

For a digital network, evaluate:

- usage
- security
- development
- economics
- governance
- treasury
- liquidity
- concentration

A healthy system can experience a poor trajectory.

A weak system can temporarily experience a strong trajectory.

---

# 17. Provenance

Every meaningful inference must be traceable:

```text
source
→ observation
→ feature
→ indicator
→ state
→ relation
→ composite relation
→ inference
→ action condition
→ outcome
```

---

# 18. System Boundaries

The system must not claim:

- certainty
- exact future prices
- causation from correlation alone
- predictive power from unvalidated temporal patterns
- independent evidence when multiple signals share the same source

---

# 19. Required Output

For each asset and timeframe:

```text
MARKET STATE
STRUCTURE
LIQUIDITY
LEVERAGE
CAPITAL
VOLATILITY
FLOW
SENTIMENT
TIME
CROSS-MARKET
VIABILITY
DISCONTINUITY
TRAJECTORY
CONTRADICTIONS
CONFIDENCE
EVIDENCE
ACTION CONDITIONS
```

---

# 20. The Concept Being Transferred

The architecture can be described without internal terminology as:

> A generative operational metaontology for recursive market intelligence.

It is positioned between a conventional ontology and software architecture.

It specifies not only what objects exist, but how objects are formed, related, transformed, validated, composed into capabilities, delegated to agents, and converted into observable system behavior.

Its central contribution is the **formation grammar**:

```text
DISTINCTION
→ REPRESENTATION
→ OPERATION
→ RELATION
→ COMPOSITION
→ STATE
→ CAPABILITY
→ AGENT
→ BEHAVIOR
→ OBSERVABLE EMERGENCE
```

This is the part that another AI system must preserve even if every internal name is replaced.
