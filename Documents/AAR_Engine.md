# AAR Engine

## Purpose

The Auction Arena Rating (AAR) Engine is the core scoring system of Auction Arena.

It converts normalized match and player performance data into transparent, deterministic ratings that determine leaderboard results.

The engine must remain independent of:

* External suppliers
* Supplier APIs
* Database implementations
* UI
* React
* HTTP
* Authentication

---

# Core Principle

> The AAR Engine calculates results. It does not collect data.

The engine receives normalized Auction Arena Contracts and applies the appropriate Rule Provider.

```text
Auction Arena Contracts
        ↓
AAR Engine
        ↓
Rule Provider
        ↓
Score Calculation
        ↓
AAR Score
        ↓
Leaderboard
```

---

# Deterministic Scoring

Given the same:

* Match data
* Player data
* Rule set
* Rule version

the engine must always produce the same result.

This provides:

* Transparency
* Reproducibility
* Debuggability
* Trust
* Historical consistency

AI must not directly determine leaderboard scores.

---

# Engine Responsibilities

The AAR Engine is responsible for:

* Processing normalized performance data
* Applying rule providers
* Calculating player impact
* Calculating team contribution
* Calculating bonuses
* Calculating penalties
* Producing explainable scores
* Maintaining rule version references
* Producing deterministic output

---

# Engine Does Not

The AAR Engine does not:

* Call external APIs
* Manage HTTP requests
* Persist supplier data
* Manage auctions
* Manage users
* Manage authentication
* Render UI
* Send notifications
* Decide which supplier to use

---

# Scoring Pipeline

```text
Completed Match
      ↓
Normalized Contracts
      ↓
Identify Relevant Players
      ↓
Load Applicable Rule Provider
      ↓
Evaluate Performance
      ↓
Calculate Components
      ↓
Calculate AAR Score
      ↓
Persist Result
      ↓
Update Leaderboard
```

---

# Rule Provider

A Rule Provider defines how normalized data is converted into meaningful scoring components.

Conceptually:

```text
IRuleProvider
```

A Rule Provider should be responsible for:

* Supported domain rules
* Metric interpretation
* Score weights
* Bonuses
* Penalties
* Special conditions

The exact interface will be determined during implementation.

---

# Scoring Components

AAR should not be treated as a single unexplained number.

A score may consist of multiple components.

Conceptually:

```text
Base Performance
        +
Impact
        +
Clutch Contribution
        +
Result Contribution
        +
Consistency
        +
Special Bonuses
        -
Penalties
        =
AAR Score
```

The actual formula must be defined separately for each supported domain/rule set.

---

# Impact

Impact represents how significantly a player's performance contributed to the outcome.

Impact must be based on measurable normalized data.

It should not simply duplicate raw statistics.

---

# Clutch

Clutch represents meaningful performance under high-pressure or decisive circumstances.

The exact definition must be deterministic and based on measurable match events.

Clutch scoring must not be subjective.

---

# Team Contribution

AAR should support evaluating both:

* Individual player performance
* Overall team contribution

The relationship between player scores and team scores must be clearly defined.

---

# Rule Versioning

Scoring rules may change over time.

Every calculated score should therefore retain a Rule Version.

Conceptually:

```text
AAR Score

Score: 142.5

Rule Version: 1.0

Calculated At: <timestamp>
```

Historical scores must not silently change because a new rule version was introduced.

---

# Explainability

Every score should be explainable.

A user should eventually be able to view:

```text
AAR Score
142.5

Performance
+80

Impact
+25

Clutch
+20

Result
+15

Penalty
-5
```

This prevents the leaderboard from becoming a black box.

---

# Recalculation

The engine should support recalculating a match when required.

Possible reasons:

* Supplier data correction
* Contract correction
* Rule correction
* Bug fix
* Manual administrative reprocessing

Recalculation must be idempotent.

---

# AAR Processing Status

Match scoring should have a processing lifecycle.

Conceptually:

```text
Pending
 ↓
Processing
 ↓
Completed
```

Failure states may include:

```text
Failed
Retrying
RequiresReview
```

The system should retain enough information to diagnose failures.

---

# Performance

The AAR Engine should be designed to process:

* One completed match
* Multiple matches
* Multiple leagues using the same match
* Historical backfills

The initial implementation should remain simple and maintainable.

Premature distributed processing should be avoided until actual scale requires it.

---

# Testing

The AAR Engine requires extensive automated testing.

Tests should cover:

* Individual metric calculations
* Bonuses
* Penalties
* Edge cases
* Missing statistics
* Boundary values
* Rule version behavior
* Recalculation
* Idempotency
* Complete match scoring

Given the deterministic nature of the engine, unit tests should be the primary validation mechanism.

---

# AI Boundary

AI may assist with:

* Auction suggestions
* Performance summaries
* Natural language explanations
* Recommendations
* Predictions

AI must not directly control:

* AAR scores
* Leaderboard rankings
* Rule execution
* Historical score calculations

AI output may inform a user, but deterministic rules determine official results.

---

# Future Extensions

Potential future capabilities:

* Advanced impact models
* Confidence scores
* Machine-learning assisted insights
* Custom league rules
* Community rule sets
* Rule simulation
* "What if?" scoring
* Historical comparisons

These should extend the engine without compromising deterministic official scoring.
