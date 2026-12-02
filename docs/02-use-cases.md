# Use Cases

**Status:** Draft. Core use cases complete.
**Last updated:** December 1, 2026

## UC-1: Log a sale

| | |
|---|---|
| **Actor** | Staff or owner |
| **Related requirements** | FR-5, FR-7, FR-8, FR-9 |
| **Preconditions** | The user is logged in. |
| **Postconditions** | Stock is reduced in the batches the items came from. The sale is saved to the sales history. A low-stock alert is raised if any product falls below its threshold. |

**Main flow**

1. The user opens the new sale screen.
2. The user searches for a product or picks it from a list.
3. The user enters a quantity. The system adds it as a line item.
4. The user repeats steps 2 and 3 for each other product in the sale.
5. The user confirms the sale.
6. The system takes stock from the oldest non-expired batch first (FIFO), reduces the stock, and saves the sale with the date, line items, and the user who logged it.
7. The system shows a confirmation message and a blank sale screen, ready for the next customer.

**Alternate flows**

| ID | Condition | What happens |
|----|-----------|--------------|
| A1 | The quantity is more than the stock available | The system blocks the sale and shows an error message. |
| A2 | The oldest batch has expired | The system skips it, takes from the next oldest batch, and flags the expired batch so staff can adjust it out. If only expired stock is left, A1 applies. |

## UC-2: Void a sale

| | |
|---|---|
| **Actor** | Owner only |
| **Related requirements** | FR-15 |
| **Preconditions** | The owner is logged in. The sale exists and is not already voided. |
| **Postconditions** | The sale is marked as voided and stays in the sales history. Stock goes back to the batches it was taken from. |

**Main flow**

1. The owner opens the sales history.
2. The owner selects a sale and chooses to void it.
3. The system marks the sale as voided (a soft delete, so it is not erased).
4. The system returns the stock to the original batches.
5. The system shows a confirmation message.

## UC-3: Record a batch

| | |
|---|---|
| **Actor** | Staff or owner |
| **Related requirements** | FR-4, FR-7, FR-8, FR-16 |
| **Preconditions** | The user is logged in. |
| **Postconditions** | A new batch exists with its quantity and expiry date. The raw ingredients used are subtracted from stock. Finished bar stock goes up by the quantity made. |

**Main flow**

1. The user opens the new batch screen.
2. The user selects the product being made.
3. The user enters the quantity made, the date made, and the expiry date.
4. The user enters the amount of each raw ingredient used.
5. The user confirms the batch.
6. The system saves the batch, subtracts the ingredients from stock, and adds the bars to stock.
7. The system shows a confirmation message.

**Alternate flows**

| ID | Condition | What happens |
|----|-----------|--------------|
| A1 | An ingredient amount is more than the stock the system shows | The system shows a warning. The user can confirm and continue, or go back and correct the amount. |
| A2 | The user confirms despite the warning | The ingredient count may go below zero. The system allows it and flags the ingredient so staff can correct the count. |

## UC-4: Adjust stock

| | |
|---|---|
| **Actor** | Staff or owner |
| **Related requirements** | FR-6, FR-17 |
| **Preconditions** | The user is logged in. |
| **Postconditions** | The stock count is changed. The adjustment is saved in the audit trail with the date, the user, the reason, and the note if there is one. |

**Main flow**

1. The user opens the adjust stock screen.
2. The user chooses what to adjust: finished bars (picked by batch) or a raw ingredient.
3. The user enters the change in quantity.
4. The user chooses a reason: expired, damaged, sample or giveaway, or count correction. For raw ingredients, delivery is also offered, for stock that arrives from a supplier.
5. If the reason needs a note, the user types one.
6. The user confirms the adjustment.
7. The system saves the adjustment, updates the stock, and shows a confirmation message.

**Alternate flows**

| ID | Condition | What happens |
|----|-----------|--------------|
| A1 | The reason is damaged, sample or giveaway, or count correction, and the note is empty | The system asks for a note before the user can confirm. |
| A2 | The reason is expired or delivery | No note is needed. The user can still add one, such as a supplier name. |

## UC-5: Log in

| | |
|---|---|
| **Actor** | Staff or owner |
| **Related requirements** | FR-1, FR-18 |
| **Preconditions** | The user has an active account. |
| **Postconditions** | The user is logged in and can do what their role allows. |

**Main flow**

1. The user enters their username and password.
2. The system checks them.
3. The system shows the user's start screen (to be decided in screen design).

**Alternate flows**

| ID | Condition | What happens |
|----|-----------|--------------|
| A1 | The username or password is wrong | The system shows an error message. |
| A2 | The password is a temporary one | The system makes the user set a new password before they can continue. |
| A3 | The account is deactivated | The system refuses the login and shows a message. |

## UC-6: Add a user

| | |
|---|---|
| **Actor** | Owner only |
| **Related requirements** | FR-2, FR-18 |
| **Preconditions** | The owner is logged in. |
| **Postconditions** | A new account exists with a temporary password. The user must change it at first login. |

**Main flow**

1. The owner opens the users screen and chooses to add a user.
2. The owner enters a name, a username, a role (owner or staff), and a temporary password.
3. The owner confirms.
4. The system saves the account and marks the password as temporary.
5. The system shows a confirmation message.

**Alternate flows**

| ID | Condition | What happens |
|----|-----------|--------------|
| A1 | The username is already taken | The system shows an error and asks for a different one. |

## UC-7: Reset a password

| | |
|---|---|
| **Actor** | Owner only |
| **Related requirements** | FR-19 |
| **Preconditions** | The owner is logged in. The user's account exists. |
| **Postconditions** | The user has a new temporary password and must change it at next login. |

**Main flow**

1. The owner opens the users screen and selects a user.
2. The owner chooses to reset the password and enters a new temporary password.
3. The owner confirms.
4. The system saves it and marks the password as temporary.
5. The system shows a confirmation message.

## UC-8: Deactivate a user

| | |
|---|---|
| **Actor** | Owner only |
| **Related requirements** | FR-20 |
| **Preconditions** | The owner is logged in. The user's account is active. |
| **Postconditions** | The user can't log in. Their name stays on past sales and adjustments. |

**Main flow**

1. The owner opens the users screen and selects a user.
2. The owner chooses to deactivate the account and confirms.
3. The system switches the account off.
4. The system shows a confirmation message.

**Alternate flows**

| ID | Condition | What happens |
|----|-----------|--------------|
| A1 | The owner tries to deactivate their own account | The system blocks it and shows an error message, so the shop always has an active owner. |

## UC-9: Archive an item

| | |
|---|---|
| **Actor** | Owner only |
| **Related requirements** | FR-3 |
| **Preconditions** | The owner is logged in. The item is a product, an ingredient, or a batch. |
| **Postconditions** | The item is hidden from daily screens and can't be sold or used. Its history is kept. |

**Main flow**

1. The owner opens the list of products, ingredients, or batches and selects an item.
2. The owner chooses to archive it and confirms.
3. The system archives the item.
4. The system shows a confirmation message.

**Restore:** the owner can restore an archived item later, which reverses the steps above.

## UC-10: View reports

| | |
|---|---|
| **Actor** | Owner only |
| **Related requirements** | FR-11, FR-12, FR-13, FR-14 |
| **Preconditions** | The owner is logged in. |
| **Postconditions** | The owner sees the chosen report. Nothing is changed. |

**Main flow**

1. The owner opens the reports screen.
2. The owner chooses a report: best sellers, about to expire, running low, or sales history.
3. For best sellers, the owner picks a period (today, this week, this month, or a custom date range) and whether to rank by units or revenue. For sales history, the owner picks a period the same way.
4. The system shows the report.

**Alternate flows**

| ID | Condition | What happens |
|----|-----------|--------------|
| A1 | The report has no results | The system shows a "no results" message. |

**Rules**

- Best sellers leaves out voided sales.
- Sales history shows voided sales, marked as voided.
- About to expire lists batches within 30 days of expiry.
- Running low lists products with fewer than 10 finished bars.

## Decisions made along the way

- **FIFO batch selection:** the system picks the batch, not staff. Worth its own ADR.
- **Expired stock is never sold.**
- **Voided sales are kept,** not deleted, so the history stays honest.
- **Recording a batch uses up ingredients automatically,** which means more typing per batch but more accurate counts.
- **Ingredient shortfalls warn instead of block,** because the shop makes the chocolate whether the system agrees or not.
- **Negative ingredient counts are allowed and flagged,** since a negative number shows the count was wrong.
- **Every stock adjustment goes in an audit trail** (date, user, reason, note).
- **Notes are required except for expired and delivery,** which keeps the common cases quick.
- **Both finished bars and raw ingredients can be adjusted.** Bars are adjusted by batch.
- **Ingredient deliveries are recorded as a stock adjustment** with the reason "delivery", instead of a separate use case. Delivery is offered for ingredients only.
- **Users log in with a unique username,** not an email address.
- **Starting passwords are temporary** and must be changed at first login, so only the staff member knows their real password.
- **The owner resets forgotten passwords.** There is no email-based reset.
- **Leaving staff are deactivated, not deleted,** so the audit trail keeps their name.
- **An owner can't deactivate their own account,** so the shop is never left without an active owner.
- **Best sellers can rank by units or revenue,** over fixed periods or a custom range.
- **The expiry warning is 30 days and the low-stock threshold is 10 bars.** Both are fixed values in the code, applied to every product.
- **Low-stock alerts cover finished bars only** in v1.
- **Each sale saves the price it was sold at,** so price changes don't rewrite history.
- **"Delete" means archive.** Products, ingredients, and batches are hidden and kept, never erased, and can be restored.
