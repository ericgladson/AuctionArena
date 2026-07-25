# Auction Arena Contracts

## Purpose

Auction Arena Contracts define the canonical internal models used throughout the platform.

External suppliers may provide data in different formats, structures, naming conventions, and levels of detail. These external formats must never leak into the Auction Arena business layer.

The Data Transformation Layer converts supplier data into Auction Arena Contracts.

The AAR Engine, services, persistence layer, and other internal components operate on these contracts rather than directly consuming supplier-specific models.

---

# Core Principle

> Auction Arena owns its domain contracts. External suppliers adapt to Auction Arena, never the other way around.

The flow is:

```text
External Supplier
        ↓
Supplier Implementation
        ↓
Data Transformation Layer
        ↓
Auction Arena Contracts
        ↓
Application / Domain Services
        ↓
AAR Engine
```

---

# Contract Categories

Contracts are broadly divided into the following categories.

## Competition Contracts

Represent the competition and league structure.

* League
* Season
* Competition
* Participant

---

## Auction Contracts

Represent the auction lifecycle.

* Auction
* AuctionPlayer
* Bid
* Team
* Squad
* Purse

---

## Match Contracts

Represent completed sporting events.

* Match
* MatchTeam
* MatchPlayer
* MatchResult
* MatchEvent
* PlayerPerformance

---

## Leaderboard Contracts

Represent calculated results.

* AARScore
* TeamScore
* LeaderboardEntry
* RankingSnapshot

---

# League

Represents a private competition created by users.

Conceptual properties:

```text
League
- Id
- Name
- Owner
- InviteCode
- Status
- CreatedAt
- UpdatedAt
```

Potential statuses:

```text
Draft
Open
Active
Completed
Archived
```

A League may contain one or more Seasons.

---

# Season

Represents a specific competition period within a League.

Conceptual properties:

```text
Season
- Id
- LeagueId
- Name
- StartDate
- EndDate
- Status
```

A Season contains:

* Auction configuration
* Participants
* Teams
* Selected players
* Matches
* Leaderboard results

---

# Participant

Represents a user participating in a League.

Conceptual properties:

```text
Participant
- Id
- LeagueId
- UserId
- DisplayName
- JoinedAt
- Status
```

A Participant may own a Team within a Season.

---

# Auction

Represents an auction session.

Conceptual properties:

```text
Auction
- Id
- SeasonId
- Status
- StartingPurse
- PlayerCount
- StartedAt
- CompletedAt
```

Possible statuses:

```text
Pending
Active
Paused
Completed
Cancelled
```

---

# AuctionPlayer

Represents a player currently available or previously offered during an auction.

Conceptual properties:

```text
AuctionPlayer
- Id
- AuctionId
- PlayerId
- BasePrice
- CurrentBid
- CurrentBidder
- Status
```

Possible statuses:

```text
Pending
Active
Sold
Unsold
Skipped
```

---

# Bid

Represents a participant's bid during an auction.

Conceptual properties:

```text
Bid
- Id
- AuctionPlayerId
- ParticipantId
- Amount
- CreatedAt
```

The Auction Service is responsible for validating bids.

Validation includes:

* Participant eligibility
* Purse availability
* Bid amount
* Active bidder restrictions
* Auction state
* Player state

---

# Team

Represents a participant's team within a Season.

Conceptual properties:

```text
Team
- Id
- SeasonId
- ParticipantId
- Name
- RemainingPurse
```

A Team owns a collection of players.

---

# Squad

Represents the players selected by a Team.

Conceptual properties:

```text
Squad
- TeamId
- PlayerId
- AcquisitionPrice
- AcquisitionType
- AcquiredAt
```

The squad model must remain independent from supplier data.

---

# Player

Represents a canonical player in Auction Arena.

Conceptual properties:

```text
Player
- Id
- DisplayName
- ExternalReferences
- Status
```

External supplier identifiers should be stored separately from the core identity.

A player may have multiple external identifiers because different suppliers may identify the same player differently.

---

# Match

Represents a completed external sporting event.

Conceptual properties:

```text
Match
- Id
- ExternalReferences
- Competition
- StartTime
- EndTime
- Status
- Teams
- Result
```

For MVP, the Match Service primarily processes completed matches.

---

# MatchEvent

Represents an event occurring during a Match.

Examples may include:

* Scoring event
* Defensive event
* Player substitution
* Dismissal
* Other sport-specific events

The contract should support extensibility without forcing every sport to expose identical events.

---

# PlayerPerformance

Represents a player's performance within a Match.

Conceptual structure:

```text
PlayerPerformance
- MatchId
- PlayerId
- Participation
- Statistics
- Events
```

The `Statistics` portion should support normalized metrics without forcing every sport to expose the same metrics.

---

# MatchResult

Represents the final result of a Match.

Conceptual structure:

```text
MatchResult
- MatchId
- Winner
- Loser
- Draw
- Status
```

The contract must support competitions where a draw, tie, or equivalent outcome is possible.

---

# Statistics

Statistics represent measurable player or team performance.

Statistics should be extensible.

Conceptually:

```text
Statistic
- Name
- Value
- Unit
- Category
```

The AAR Engine should consume meaningful normalized statistics rather than raw supplier JSON.

---

# AAR Score

Represents the calculated Auction Arena Rating for a player or team.

Conceptual structure:

```text
AARScore
- EntityId
- MatchId
- Score
- Components
- RuleVersion
- CalculatedAt
```

The score should retain enough information to explain how it was calculated.

---

# Score Components

A score should be explainable rather than appearing as a black box.

Conceptually:

```text
ScoreComponent
- Name
- Value
- Weight
- Contribution
- RuleReference
```

Example:

```text
Performance Score
+ Impact Bonus
+ Clutch Bonus
+ Result Bonus
= AAR Score
```

The exact scoring formula is defined in `AAR_Engine.md`.

---

# LeaderboardEntry

Represents a team's position in a leaderboard.

Conceptual structure:

```text
LeaderboardEntry
- SeasonId
- TeamId
- Rank
- TotalScore
- MatchCount
- PreviousRank
- RankChange
```

The Leaderboard Service should be able to produce:

* Match leaderboard
* Weekly leaderboard
* Season leaderboard
* Historical rankings

---

# RankingSnapshot

Represents a historical state of a leaderboard.

Snapshots allow the platform to answer questions such as:

* What was the ranking after a particular match?
* What was the ranking last week?
* How did a team move through the season?

---

# External References

External identifiers must never become the primary Auction Arena identity.

Conceptually:

```text
ExternalReference
- Supplier
- ExternalId
- EntityType
```

Example:

```text
Player
    ↓
ExternalReferences
    ├── Supplier A → 12345
    ├── Supplier B → abc-456
    └── Supplier C → player-789
```

This allows suppliers to be replaced without changing Auction Arena identities.

---

# Contract Rules

1. Contracts must not depend on supplier-specific models.
2. Contracts must not contain supplier-specific business logic.
3. External identifiers must remain separate from Auction Arena identifiers.
4. Contracts should support extensibility.
5. Contracts should contain enough information for deterministic processing.
6. Contracts should support traceability back to the source data.
7. Contracts should not expose raw supplier JSON to business services.
8. AAR calculations must be reproducible from persisted normalized data.
9. Contract changes must be versioned where compatibility requires it.
10. The domain model must not be designed around the limitations of one supplier.

---

# Future Considerations

Potential future contracts include:

* Trade
* Transfer
* Tournament
* Playoff
* Prediction
* AIRecommendation
* Notification
* Achievement
* UserPreference

These are outside the MVP unless explicitly added later.

---

# Source of Truth

The contract definitions in this document represent the intended canonical data model.

Implementation details may evolve, but business services and the AAR Engine must remain independent of external supplier formats.
