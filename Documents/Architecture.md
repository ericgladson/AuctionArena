# Auction Arena Architecture

# High Level Architecture

```text
                            Clients
                     (Web / Mobile Future)
                               │
                               ▼
                         React Frontend
                               │
                      REST API / SignalR
                               │
                               ▼
                       ASP.NET Core API
                               │
      ┌────────────────────────┼─────────────────────────┐
      │                        │                         │
 Auction Service        Match Service        Leaderboard Service
      │                        │                         │
      └────────────────────────┼─────────────────────────┘
                               │
                               ▼
                    Auction Arena Contracts
                               │
                               ▼
                      Business Rule Engine
                               │
                               ▼
                      Domain Rule Providers
                               │
                               ▼
                     Data Transformation Layer
                               │
                               ▼
                   Supplier Implementations
                               │
                               ▼
                      External Suppliers

────────────────────────────────────────────────────────────────

                         SQL Server Database
                               ▲
                               │
      Auction Service • Match Service • Leaderboard Service
```

---

# Core Components

## Auction Service

Responsible for

- Live auction management
- Bid validation
- Purse validation
- Active bidder restrictions
- Auction timers
- Auction completion

---

## Team Service

Responsible for

- Squad management
- Player ownership
- Captain selection
- Vice Captain selection
- Remaining purse

---

## Match Service

Responsible for

- Importing completed matches
- Importing player statistics
- Data normalization
- Triggering AAR calculations

---

## Leaderboard Service

Responsible for

- Match leaderboard
- Weekly leaderboard
- Season leaderboard
- Historical rankings

---

# AAR Engine

The AAR (Auction Arena Rating) Engine is the core of the platform.

Instead of building sport-specific logic into the application, the engine operates on normalized data.

Flow:

External Supplier Data

↓

Data Transformation Layer

↓

Auction Arena Contracts

↓

AAR Engine

↓

Leaderboard

The engine operates exclusively on Auction Arena Contracts and is completely independent of external suppliers or domain-specific data formats.

---

# Data Transformation Layer

The Data Transformation Layer is responsible for converting external supplier data into Auction Arena Contracts.

Responsibilities

- Mapping supplier data
- Validating supplier responses
- Normalizing external data
- Producing Auction Arena Contracts
- Hiding supplier specific implementations from the business layer

This layer acts as the boundary between external integrations and the Auction Arena domain.

---

# Auction Arena Contracts

Auction Arena owns its canonical domain model.

Every external supplier must produce these contracts before data enters the business layer.

Examples include

```
Match

Team

Player

PlayerPerformance

Event

Statistics

Result
``````

The AAR Engine only consumes these contracts and is never coupled to external supplier models.

---

# Rule Providers

Rule Providers define how normalized data is interpreted and scored by the AAR Engine.

Responsibilities

- Performance calculations
- Contribution calculations
- League-specific rules
- Bonus calculations
- Custom scoring algorithms

Rule Providers allow scoring logic to evolve independently from the rest of the platform.

---

# External Sports Providers

External suppliers provide raw data to the platform.

The application should never depend directly on supplier-specific models.

```
ISupplier

↓

Supplier Implementation

↓

Data Transformation Layer

↓

Auction Arena Contracts
```

Suppliers can be replaced or extended without impacting the business layer.

---

# Future AI Usage

Artificial Intelligence will enhance the user experience but will never determine leaderboard scores.

Future AI features include:

- Auction price suggestions
- Draft recommendations
- Trade suggestions
- Match insights
- Performance predictions
- Natural language summaries

Leaderboard calculations will always be deterministic and rule based.

---

# Technology Stack

Frontend

- React

Backend

- ASP.NET Core

Realtime

- SignalR

Database

- SQL Server

ORM

- Entity Framework Core

Hosting

- Azure (Future)

---

# Design Principles

- Domain-driven architecture
- Generic AAR Engine
- Supplier-independent integrations
- Canonical domain contracts
- Modular services
- Transparent and deterministic scoring
- Extensible rule engine
- Replaceable external integrations
- Automation over manual processes