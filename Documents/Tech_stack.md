# Technology Stack

## Purpose

This document records the technologies selected for Auction Arena and the reasoning behind them.

Technology choices should support:

* Maintainability
* Learning
* Performance
* Scalability
* Developer productivity
* Future extensibility

---

# Frontend

## React

Responsibilities:

* User interface
* Auction experience
* Player cards
* League management
* Leaderboards
* Statistics
* Interactive visualizations

---

# Backend

## ASP.NET Core

Responsibilities:

* REST APIs
* Business orchestration
* Authentication integration
* Match processing
* Auction APIs
* Leaderboard APIs
* Integration with application/domain layers

---

# Realtime Communication

## SignalR

Used for features requiring live updates.

Potential uses:

* Live bidding
* Auction timers
* Bid updates
* Purse updates
* Auction state
* Future notifications

REST remains the primary request/response mechanism.

---

# Database

## SQL Server

Used for persistent application data.

Primary responsibilities:

* Users
* Leagues
* Seasons
* Auctions
* Teams
* Players
* Matches
* Performances
* AAR scores
* Leaderboards
* Historical records

---

# ORM

## Entity Framework Core

Used for database access and object-relational mapping.

Responsibilities:

* Entity mapping
* Database queries
* Persistence
* Migrations
* Transactions

EF Core usage should remain behind appropriate application/domain boundaries.

---

# Testing

Initial testing strategy:

* xUnit
* Unit tests
* Integration tests
* API tests

The exact test tooling may evolve as implementation progresses.

---

# Version Control

## Git

Used for source control.

## GitHub

Used for:

* Repository hosting
* Pull requests
* Code review
* Issue tracking
* Project collaboration

---

# Documentation

## Markdown

Project architecture and engineering decisions are documented using Markdown.

Documentation is treated as part of the project rather than an afterthought.

---

# Hosting

## Azure

Azure is the preferred future hosting platform.

Specific services will be selected as deployment requirements become clearer.

---

# AI Development Assistance

AI coding assistance may be used to support development and learning.

AI tools must follow:

* Architecture.md
* Contracts.md
* Suppliers.md
* AAR_Engine.md
* CodingStandards.md

AI-generated code must be reviewed and understood before being committed.

---

# Technology Selection Principles

1. Prefer well-supported technologies.
2. Avoid unnecessary dependencies.
3. Prefer simple solutions for MVP.
4. Do not optimize prematurely.
5. New dependencies require justification.
6. Technology choices must not violate architectural boundaries.
7. AI-generated implementation must remain understandable to the developer.
