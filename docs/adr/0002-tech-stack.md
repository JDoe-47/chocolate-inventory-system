# ADR 0002: Tech stack

**Status:** Accepted
**Date:** December 1, 2026

## Context

The system is a web app for a small shop with fewer than 20 products and a handful of staff on desktop computers with reliable internet (NFR-1, NFR-2, NFR-3). It needs logins, two roles, account deactivation, and an audit trail. The developer is still learning and works alone, so fewer moving parts is better.

## Decision

- **Language and framework:** Python with Django, building both the backend and the pages users see (server-rendered pages, so there's no separate frontend app).
- **Database:** PostgreSQL.
- **Hosting:** not decided yet. This will be its own ADR during the deployment step.

## Alternatives considered

| Option | Why not |
|--------|---------|
| Node.js with React | Two layers to learn at once, and login and roles would need to be built by hand. |
| SQLite | Simpler to set up, but weaker when several staff write at the same time, and many hosts reset files on restart. |

## Consequences

**Good:**

- Django has built-in login, password hashing, a user model with an active switch, and permissions. That covers most of UC-5 to UC-8.
- One language and one codebase to learn and maintain.
- PostgreSQL is reliable for stock and sales data and is widely used in industry.

**Bad:**

- PostgreSQL needs more setup than SQLite, both locally and when deploying.
- Server-rendered pages feel less interactive than a React app. For a counter system with simple forms, that's an acceptable tradeoff.
