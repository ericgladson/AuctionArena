# Auction Arena MVP

## Goal

Deliver a fast, scalable and enjoyable private fantasy auction platform capable of supporting a complete IPL season with automatic leaderboard updates after every completed match.

---

# Scope

## Sport

- IPL Cricket

Only a single sport will be supported during MVP.

Future sports will be added using the adapter architecture.

---

# Users

- Private leagues
- 10–15 participants
- Invite only

---

# Auction

Features

- Live bidding
- Active bidder restrictions
- Auction timer
- Purse management
- Player queue
- Player ownership
- Auction history

---

# Team Management

Each team supports

- Squad
- Captain
- Vice Captain
- Remaining purse

---

# Match Processing

After every completed IPL match

```
Import Match

↓

Import Player Statistics

↓

Normalize Statistics

↓

Execute AAR Engine

↓

Update Leaderboard
```

No manual intervention should be required.

---

# Leaderboard

Automatically updated after every completed match.

Supported rankings

- Match Ranking
- Season Ranking

---

# Score Transparency

Every player score should include a detailed breakdown.

Example

Virat Kohli

- Runs
- Strike Rate Bonus
- Boundary Bonus
- Captain Bonus
- Winning Bonus
- Total Score

Users should always understand how their points were calculated.

---

# External Data

The MVP will consume external sports APIs.

Examples

- Cricbuzz
- CricAPI
- ESPN

The implementation will use provider abstractions so APIs can be replaced without affecting business logic.

---

# Tech Stack

Frontend

- React

Backend

- ASP.NET Core

Database

- SQL Server

Realtime

- SignalR

ORM

- Entity Framework Core

---

# Out of Scope

The following are intentionally excluded from the MVP.

- AI pricing suggestions
- Public leagues
- Payments
- Trading
- Fantasy transfers
- Mobile applications
- Notifications
- Chat
- Admin analytics
- Multi-sport support

---

# Success Criteria

The MVP is considered successful when users can

- Create a private league
- Join an auction
- Build teams
- Complete an auction quickly
- Automatically import completed IPL matches
- Automatically calculate player scores
- Automatically update leaderboards
- View transparent player score breakdowns

without requiring manual score updates.