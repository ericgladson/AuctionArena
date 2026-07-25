# Auction Arena Roadmap

## Purpose

This roadmap defines the intended evolution of Auction Arena.

The roadmap is milestone-based rather than date-based.

Features may be reprioritized as the product and technical requirements evolve.

---

# Phase 0 — Foundation

Status: Completed / In Progress

Goals:

* Define product vision.
* Establish architecture.
* Define MVP.
* Establish engineering documentation.
* Establish repository and development workflow.

Key documents:

* Vision.md
* Architecture.md
* MVP.md
* Contracts.md
* Suppliers.md
* AAR_Engine.md
* TechStack.md
* CodingStandards.md
* Roadmap.md
* Decisions.md

---

# Phase 1 — Solution Foundation

Goals:

* Create solution structure.
* Establish project boundaries.
* Configure database.
* Configure EF Core.
* Establish testing projects.
* Establish development environment.
* Implement initial domain models.
* Establish API foundation.

Outcome:

A clean, buildable Auction Arena solution.

---

# Phase 2 — League Foundation

Goals:

* Create League
* Join League
* Private invite mechanism
* Participant management
* Season management
* Basic league configuration

Outcome:

Users can create and join private competitions.

---

# Phase 3 — Auction Engine

Goals:

* Auction creation
* Player pool
* Purse management
* Bid validation
* Active bidder restrictions
* Auction timers
* Player ownership
* Team/squad management
* Auction completion
* Realtime updates using SignalR

Outcome:

A fast, reliable and engaging live auction experience.

---

# Phase 4 — AAR Engine

Goals:

* Canonical match contracts
* Supplier integration
* Data transformation
* Completed match detection
* Automatic match import
* Player performance normalization
* Rule Provider
* AAR calculations
* Score explainability
* Rule versioning

Outcome:

Completed matches automatically produce deterministic player/team scores.

---

# Phase 5 — Leaderboards and Statistics

Goals:

* Match leaderboard
* Weekly leaderboard
* Season leaderboard
* Historical rankings
* Player statistics
* Team statistics
* Rank movement
* Performance trends
* AAR breakdown

Outcome:

Users can follow their team's performance throughout a competition without manual updates.

---

# Phase 6 — User Experience

Goals:

* Rich player cards
* Auction animations
* Responsive UI
* Better auction feedback
* Improved leaderboard presentation
* Match insights
* Performance visualizations
* Improved mobile experience

Outcome:

Auction Arena becomes a polished and engaging product rather than simply a functional system.

---

# Phase 7 — Reliability and Deployment

Goals:

* Production deployment
* Monitoring
* Logging
* Error tracking
* Database backups
* Performance testing
* API rate-limit protection
* Supplier failure handling
* Automated deployments

Outcome:

Auction Arena becomes a reliable hosted service.

---

# Phase 8 — Expansion

Potential capabilities:

* Additional competition types
* Additional sports/domains
* Multiple suppliers
* Supplier failover
* Advanced statistics
* Trading
* Transfers
* Tournaments
* Public leagues

---

# Phase 9 — AI Enhancements

Potential capabilities:

* Auction price suggestions
* Draft recommendations
* Trade suggestions
* Performance summaries
* Natural language statistics
* Predictive insights
* Personalized recommendations

AI remains an enhancement layer and does not replace deterministic official scoring.

---

# Roadmap Principles

* Build the MVP before expanding scope.
* Prefer working vertical slices.
* Avoid premature infrastructure complexity.
* Validate the core user experience early.
* Keep the AAR Engine deterministic.
* Keep suppliers replaceable.
* Prioritize automation over manual processes.
* Expand only after the core platform is stable.
