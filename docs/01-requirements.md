# Requirements: Chocolate Inventory System

**Status:** Approved v1
**Last updated:** December 1, 2026
**Client review:** Approved on December 1, 2026

## 1. Overview

A web-based inventory system for a local artisan chocolate shop that makes bean-to-bar chocolate in small batches. The shop sells in person and online, and currently has no formal way of tracking inventory.

The two problems the client wants solved:

- Stock expires and gets wasted.
- Popular items run out.

## 2. Users

| Role | Who | Can do |
|------|-----|--------|
| Owner | Shop owner | Everything staff can do, plus view reports, archive items, and manage users |
| Staff | Shop employees | Record batches, log sales, and adjust stock |

## 3. Functional requirements

| ID | Requirement | Who |
|----|-------------|-----|
| FR-1 | The system has two roles: owner and staff. | All |
| FR-2 | The owner can add users with a name, a unique username, a role, and a temporary password. | Owner |
| FR-3 | The owner can archive products, ingredients, and batches. Archived items are hidden from daily screens, can't be sold or used, keep their history, and can be restored. | Owner |
| FR-4 | Staff can record a new batch. | Staff, Owner |
| FR-5 | Staff can log a sale. | Staff, Owner |
| FR-6 | Staff can adjust stock (for example, breakage or expiry). | Staff, Owner |
| FR-7 | The system tracks three kinds of stock: raw ingredients, batches, and finished bars. | All |
| FR-8 | Each batch has an expiry date. | All |
| FR-9 | The system alerts users when finished bars of a product fall below 10. The same threshold applies to every product. Ingredients have no low-stock alert in v1. | All |
| FR-10 | The system flags batches that are within 30 days of their expiry date. | All |
| FR-11 | The owner can view a best sellers report, ranked by units sold or by revenue (the owner can switch). The period is today, this week, this month, or a custom date range. Voided sales are left out. | Owner |
| FR-12 | The owner can view an about-to-expire report listing batches within 30 days of expiry. | Owner |
| FR-13 | The owner can view a running-low report listing products with fewer than 10 finished bars. | Owner |
| FR-14 | The owner can view individual sales (date, product, quantity, price, and who logged it). Voided sales are shown marked as voided. | Owner |
| FR-15 | The owner can void a sale. Stock returns to the original batch, and the sale stays in the history marked as voided. | Owner |
| FR-16 | Recording a batch subtracts the raw ingredients used. If an ingredient is short, the system warns but allows it, and may show a negative count flagged for correction. | Staff, Owner |
| FR-17 | Staff can adjust finished bars (by batch) and raw ingredients, choosing a reason: expired, damaged, sample or giveaway, or count correction. Raw ingredients also have a delivery reason, used when stock arrives from a supplier. A note is required for every reason except expired and delivery. Each adjustment is saved in an audit trail with the date, the user, and the reason. | Staff, Owner |
| FR-18 | Users log in with a username and password. A user with a temporary password must set a new one before continuing. | All |
| FR-19 | The owner can reset a user's password by setting a new temporary password. | Owner |
| FR-20 | The owner can deactivate a user. Deactivated users can't log in, and their name stays on past records. An owner can't deactivate their own account. | Owner |
| FR-21 | Each product has a price. Each sale saves the price it was sold at, so later price changes don't alter past sales. | Owner, Staff |

## 4. Constraints and non-functional requirements

| ID | Constraint |
|----|------------|
| NFR-1 | Web application, designed desktop-first. Staff use a counter computer. |
| NFR-2 | Requires an internet connection. No offline mode. The shop's connection is reliable. |
| NFR-3 | Fewer than 20 products. No need to design for large scale. |

## 5. Out of scope for version 1

- Automatic sync with the shop's online store (see [ADR 0001](adr/0001-no-online-store-integration-in-v1.md)). Online orders are entered by hand.
- Mobile and tablet layouts.
- Offline use.
- Low-stock alerts for ingredients.
- Per-product low-stock thresholds.
- Settings screen. The low-stock threshold (10 bars) and the expiry warning (30 days) are fixed values in the code.

## 6. Open questions

None right now.
