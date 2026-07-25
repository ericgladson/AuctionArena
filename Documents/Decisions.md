# Architecture and Engineering Decisions

## Purpose

This document records important decisions made during Auction Arena development.

The purpose is to preserve context and explain why the system was designed a particular way.

Decisions may be superseded in the future, but historical decisions should remain documented.

---

# ADR-001 — Generic Platform Architecture

Status: Accepted

## Decision

Auction Arena will use a generic architecture rather than implementing the platform around a single sport or domain.

## Reason

The platform should support multiple sports and competition types without requiring architectural rewrites.

---

# ADR-002 — Canonical Auction Arena Contracts

Status: Accepted

## Decision

External supplier data must be transformed into Auction Arena Contracts before entering the business layer.

## Reason

This prevents supplier-specific structures from leaking into the domain.

---

# ADR-003 — Supplier Abstraction

Status: Accepted

## Decision

External suppliers must be accessed through replaceable supplier implementations.

## Reason

Suppliers may change due to:

* Cost
* Availability
* Rate limits
* Data quality
* Coverage
* Licensing

The business layer must remain unaffected.

---

# ADR-004 — Deterministic AAR Scoring

Status: Accepted

## Decision

Official AAR scores and leaderboard rankings will be calculated using deterministic rule-based logic.

## Reason

Leaderboard results must be:

* Transparent
* Reproducible
* Testable
* Trustworthy

AI should not directly determine official scores.

---

# ADR-005 — Automatic Completed Match Processing

Status: Accepted

## Decision

Completed matches should be detected and imported automatically without requiring manual data entry.

## Reason

Manual match processing would undermine the seamless user experience.

---

# ADR-006 — Polling for MVP Match Completion

Status: Accepted

## Decision

The MVP will use configurable polling around the expected completion time of matches rather than requiring continuous real-time match processing.

## Reason

The product does not require live match scoring for the initial experience.

Polling reduces unnecessary complexity and API usage while still allowing automatic post-match processing.

---

# ADR-007 — SQL Server

Status: Accepted

## Decision

SQL Server will be the primary relational database for the initial implementation.

## Reason

It aligns well with the .NET ecosystem and provides strong relational capabilities for the Auction Arena domain.

---

# ADR-008 — Entity Framework Core

Status: Accepted

## Decision

Entity Framework Core will be used as the initial ORM.

## Reason

It provides strong integration with ASP.NET Core and supports productive development while allowing SQL Server-specific capabilities where required.

---

# ADR-009 — React Frontend

Status: Accepted

## Decision

React will be used for the web frontend.

## Reason

React provides a strong foundation for an interactive auction experience and future rich statistics interfaces.

---

# ADR-010 — SignalR for Realtime Auction Experience

Status: Accepted

## Decision

SignalR will be used for realtime auction events and UI updates.

## Reason

Live auctions require low-latency updates for:

* Bids
* Timers
* Player state
* Purse changes
* Auction status

REST APIs remain appropriate for normal request/response operations.

---

# ADR-011 — AI as an Assistance Layer

Status: Accepted

## Decision

AI may provide recommendations and insights but must not control deterministic business outcomes.

## Reason

AI is useful for:

* Recommendations
* Summaries
* Predictions
* User assistance

But official scoring must remain deterministic and explainable.

---

# ADR-012 — Documentation as Source of Engineering Context

Status: Accepted

## Decision

Architecture and engineering decisions will be documented in Markdown within the repository.

## Reason

The documentation provides:

* Developer onboarding
* Architectural context
* AI coding assistant context
* Decision history
* Long-term project memory

---

# ADR-013 — AI-Assisted Development

Status: Accepted

## Decision

AI coding assistants may be used during development, but generated code must be reviewed and understood before being committed.

## Reason

Auction Arena is both a product and a learning project.

AI should accelerate development and improve learning rather than encourage blind code generation.

---

# ADR-014 — Documentation-First, Incremental Development

Status: Accepted

## Decision

Major architectural decisions should be documented before implementation, while implementation details may be refined during development.

## Reason

This balances architectural discipline with practical iteration.

The project should avoid both:

* Coding without a plan
* Excessive documentation before implementation

The intended workflow is:

```text
Design
 ↓
Understand
 ↓
Implement
 ↓
Test
 ↓
Review
 ↓
Document
 ↓
Commit
```
