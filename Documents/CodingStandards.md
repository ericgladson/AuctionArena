# Coding Standards

## Purpose

These standards define the development conventions for Auction Arena.

The goal is readable, maintainable, testable code rather than maximum code density.

---

# General Principles

* Prefer readability over cleverness.
* Keep classes focused.
* Keep methods focused.
* Avoid unnecessary abstractions.
* Avoid premature optimization.
* Do not introduce dependencies without justification.
* Follow established architecture boundaries.
* Code should be easy for another developer to understand.

---

# C# Standards

## Explicit Types

Prefer explicit types when they improve readability.

```csharp
Player player = new Player();
```

Avoid unnecessary use of:

```csharp
var player = new Player();
```

`var` may still be used where the type is obvious and readability is improved.

---

# Naming

Use:

* PascalCase for classes, methods and public properties.
* camelCase for local variables and parameters.
* Meaningful names.
* Avoid unexplained abbreviations.

Examples:

```text
AuctionService
CalculateAarScore()
remainingPurse
```

---

# Methods

Methods should:

* Have one clear responsibility.
* Remain reasonably small.
* Avoid deeply nested logic.
* Preferably remain within approximately 10–15 logical lines when practical.

If a method becomes difficult to understand, consider extracting focused private methods.

---

# Classes

Classes should have a single clear responsibility.

Avoid large classes such as:

```text
AuctionService
    + database logic
    + HTTP logic
    + scoring
    + validation
    + notification
```

Instead, separate responsibilities appropriately.

---

# Dependency Injection

Use constructor dependency injection.

Avoid service locator patterns.

Example:

```csharp
public AuctionService(
    IAuctionRepository auctionRepository,
    IBidValidator bidValidator)
{
    ...
}
```

---

# Async Programming

Use asynchronous APIs for I/O-bound operations.

Avoid blocking async calls.

Prefer:

```csharp
await service.GetAsync();
```

over:

```csharp
service.GetAsync().Result;
```

Avoid unnecessary asynchronous work inside loops.

Where multiple independent operations can safely execute concurrently, consider appropriate batching or parallelization.

---

# Controllers

Controllers should remain thin.

Controllers should:

* Validate request shape
* Call application services
* Return appropriate responses

Controllers should not contain:

* Business rules
* AAR calculations
* Supplier transformation logic
* Complex database queries

---

# Business Logic

Business logic belongs in the appropriate domain/application components.

Do not place business logic directly inside:

* Controllers
* React components
* EF Core configuration
* Supplier clients

---

# External Integrations

External supplier calls must remain behind abstractions.

Business logic must never directly call supplier SDKs or APIs.

Use:

```text
Supplier
    ↓
Transformation
    ↓
Contract
    ↓
Business Logic
```

---

# Entity Framework Core

* Keep database access organized.
* Avoid unnecessary tracking for read-only queries.
* Use migrations for schema changes.
* Avoid N+1 query patterns.
* Keep queries understandable.
* Use transactions where business consistency requires them.
* Do not expose EF entities directly from public APIs unless explicitly justified.

---

# SQL

* Use meaningful table and column names.
* Avoid `SELECT *`.
* Index based on actual query requirements.
* Review query performance for frequently executed operations.
* Avoid unnecessary database round trips.

---

# API Design

APIs should:

* Use meaningful resource names.
* Return appropriate HTTP status codes.
* Validate input.
* Return consistent error structures.
* Avoid exposing internal implementation details.
* Use DTOs for API boundaries where appropriate.

---

# Error Handling

Do not use exceptions for normal control flow.

Errors should:

* Be meaningful.
* Be logged at appropriate levels.
* Avoid exposing sensitive internal information.
* Preserve enough context for diagnosis.

---

# Logging

Logs should contain useful contextual information.

Examples:

```text
LeagueId
SeasonId
AuctionId
MatchId
PlayerId
Supplier
CorrelationId
```

Avoid logging:

* Passwords
* Tokens
* Secrets
* Sensitive personal information

---

# Testing

Every significant business rule should have automated tests.

Priority:

1. AAR calculations
2. Bid validation
3. Purse validation
4. Auction state transitions
5. Match processing
6. Contract transformation
7. Leaderboard calculations

---

# Comments

Comments should explain **why**, not simply repeat **what** the code does.

Bad:

```csharp
// Increment count by one
count++;
```

Good:

```csharp
// Preserve the previous rank so the UI can display rank movement.
```

---

# Git Standards

Commits should be meaningful.

Prefer:

```text
Add auction bid validation
Add match contract models
Implement AAR score calculation
Add completed match polling
```

Avoid:

```text
changes
fix
test
stuff
updates
```

---

# AI-Assisted Development

AI-generated code must be:

1. Reviewed.
2. Understood.
3. Tested.
4. Adjusted to project standards.
5. Committed only after verification.

Do not blindly accept generated architecture or dependencies.

AI should assist development, not replace engineering decisions.
