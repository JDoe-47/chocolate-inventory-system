# ADR 0001: No online store integration in version 1

**Status:** Accepted
**Date:** December 1, 2026

## Context

The shop sells both in person and through an online store built on Shopify. Shopify offers an API that could keep stock counts in sync with this system automatically.

## Decision

Version 1 will not integrate with the online store. Staff will enter online orders into the system by hand.

## Consequences

**Good:**

- Faster and simpler to build, with fewer things that can break.
- No dependency on a third-party API, its rate limits, or its authentication.
- Easier to test.

**Bad:**

- Online orders don't update stock automatically, so counts can drift if orders are entered late or forgotten.
- Stock changes have to be entered in two places.

## Revisit

Integration can be added as a version 2 feature once the core system is stable.
