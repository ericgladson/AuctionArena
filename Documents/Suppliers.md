# External Suppliers

## Purpose

Auction Arena relies on external suppliers to obtain completed match and performance data.

Suppliers are external dependencies and must remain completely replaceable.

The platform must never allow a supplier's API structure, naming conventions, limitations, or availability to dictate the internal domain model.

---

# Supplier Architecture

```text
External Supplier
        ↓
Supplier Implementation
        ↓
Supplier Response
        ↓
Validation
        ↓
Data Transformation
        ↓
Auction Arena Contracts
        ↓
Business Layer
```

The AAR Engine never consumes supplier data directly.

---

# Supplier Abstraction

All external data providers should be accessed through an internal abstraction.

Conceptually:

```text
ISupplier
```

The interface should represent Auction Arena's requirements rather than copying an external API.

The exact interface will be defined during implementation.

---

# Supplier Responsibilities

A supplier implementation may be responsible for:

* Fetching competitions
* Fetching scheduled matches
* Fetching match status
* Fetching completed match data
* Fetching player statistics
* Fetching team statistics
* Fetching relevant performance events
* Handling supplier authentication
* Handling supplier-specific request formats
* Handling supplier-specific response formats

Supplier implementations must not perform AAR scoring.

---

# Supplier Independence

The application should never contain logic such as:

```text
if Supplier == X
    calculate score differently
```

Instead:

```text
Supplier
    ↓
Transformation
    ↓
Canonical Contract
    ↓
AAR Engine
```

This ensures supplier replacement does not affect the business layer.

---

# Supplier Selection Criteria

Suppliers should be evaluated based on:

* Data richness
* Data accuracy
* Coverage
* Historical data availability
* Match completion data
* Player statistics
* Event-level data
* API reliability
* API latency
* Rate limits
* Free-tier availability
* Cost
* Authentication complexity
* Documentation quality
* Terms of use
* Commercial licensing
* Long-term availability

For MVP, preference should be given to suppliers with a viable free tier where legally and technically appropriate.

---

# Free Supplier Strategy

The MVP should avoid unnecessary paid dependencies.

However, "free" must not automatically mean "best".

A supplier should be selected based on the combination of:

```text
Data Quality
+
Coverage
+
Reliability
+
Rate Limits
+
Free Availability
+
Legal / Usage Constraints
```

Supplier choices should be documented in this file and revisited when requirements change.

---

# Match Completion Detection

Auction Arena does not require continuous live match processing for MVP.

The Match Service should use a polling strategy.

Conceptually:

```text
Match Scheduled
      ↓
Expected End Time
      ↓
Polling Begins
      ↓
Supplier Status Check
      ↓
Completed?
   ↙       ↘
 No         Yes
 ↓           ↓
Retry      Import
             ↓
       Normalize Data
             ↓
         AAR Engine
```

Polling frequency should be configurable.

The system should avoid unnecessary API calls before the expected completion window.

---

# Automatic Import

Once a match is detected as completed:

1. Retrieve the final match result.
2. Retrieve relevant player/team statistics.
3. Retrieve required performance events.
4. Validate the response.
5. Transform supplier data into Auction Arena Contracts.
6. Persist normalized data.
7. Trigger AAR calculation.
8. Update leaderboard data.
9. Record processing status.

The process should require no manual intervention for normal operation.

---

# Retry Strategy

Supplier failures should not immediately result in permanent match processing failure.

The system should support:

* Retry attempts
* Configurable retry delay
* Exponential backoff where appropriate
* Maximum retry count
* Failure logging
* Processing status tracking

---

# Idempotency

Import operations must be idempotent.

If the same completed match is received multiple times, the platform must not:

* Duplicate matches
* Duplicate player performances
* Duplicate score calculations
* Duplicate leaderboard points

The system should be able to safely reprocess a match when required.

---

# Supplier Data Validation

External data should be treated as untrusted input.

Validation should occur before data reaches the business layer.

Validation should cover:

* Required fields
* Identifier validity
* Match status
* Player references
* Team references
* Numeric ranges
* Duplicate events
* Inconsistent results
* Missing statistics

Invalid data should be logged and handled without crashing unrelated processing.

---

# Data Transformation

Supplier-specific data is transformed into Auction Arena Contracts.

Example:

```text
Supplier JSON
      ↓
Supplier DTO
      ↓
Transformation
      ↓
Match Contract
      ↓
PlayerPerformance Contract
      ↓
AAR Engine
```

Supplier DTOs must not be passed into application or domain services.

---

# Supplier Health

The platform should track supplier health where practical.

Potential metrics:

* Request success rate
* Request latency
* Error rate
* Rate-limit events
* Last successful request
* Last failed request
* Match import failures
* Transformation failures

Future versions may expose supplier health through monitoring dashboards.

---

# Caching

Caching may be introduced where it reduces unnecessary supplier requests.

Potential cache candidates:

* Match metadata
* Competition metadata
* Player metadata
* Historical results

Caching must never compromise correctness of completed match statistics.

---

# Multiple Suppliers

The architecture should support multiple suppliers.

Possible strategies include:

```text
Primary Supplier
      ↓
Failure / Missing Data
      ↓
Secondary Supplier
```

or:

```text
Supplier A ─┐
Supplier B ─┼→ Transformation → Contract
Supplier C ─┘
```

Supplier-specific differences should be resolved before the data reaches the business layer.

---

# Supplier Documentation

For every selected supplier, document:

* Supplier name
* API documentation
* Supported data
* Free-tier details
* Rate limits
* Authentication
* Endpoint requirements
* Historical data availability
* Match status availability
* Player statistics availability
* Known limitations
* Terms of use
* Implementation status

The actual supplier list should be maintained here rather than in `Architecture.md`.

---

# Supplier Replacement Rule

A supplier must be replaceable without modifying:

* AAR Engine
* Leaderboard Service
* Auction Service
* React frontend
* Core domain contracts

Only supplier implementation and transformation logic should normally require changes.

---

# Future Considerations

Potential future improvements:

* Multiple supplier fallback
* Supplier data reconciliation
* Data confidence scoring
* Historical backfill
* Automated supplier health monitoring
* Supplier comparison
* Automatic supplier failover

These are not required for the initial MVP.
