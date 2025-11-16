Flying Fleet will keep track of internal accounting events, like new bills, finalizing bill, receiving payments and more. All those internal events will be reflected in the accounting journal automatically using the following logic.

Debit / credit are meant to be an account, which could be either taken from the account plan or a debitor/creditor account which will not appear in the balance sheet.

## To be implemented
- An additional flag (transmitted) to mark an entry as passed to external system.
- When the accounting system is enabled the exports towards the different accounting system must use the accounting journal.
- When the tramitted flag is set, then the entries are read-only.

# New bill / new entry due to movement

| What | Debit | Credit |
|-------|-------|--------|
| Article | Member | Article Account |
| Rounding | Main Debtor | Rounding Account |

When a movement entry is modified, the internal accounting entries are removed and re-creacted.
## To be implemented
If the transited flag is set, then a set of "cancel" entries must be created instead of deleting before re-creating the modified entries.

# New bill / new entry due to fuel (to be implemented)

| What | Debit | Credit |
|-------|-------|--------|
| Article | Member | Article Account |
| Rounding | Main Debtor | Rounding Account |

# New bill / new entry due to instruction (to be implemented)

| What | Debit | Credit |
|-------|-------|--------|
| Article | Member | Article Account |
| Rounding | Main Debtor | Rounding Account |

When a movement entry is modified, the internal accounting entries are removed and re-creacted.
If the transited flag is set, then a set of "cancel" entries must be created instead of deleting before re-creating the modified entries.

# New bill / new entry due to voucher

| What | Debit | Credit |
|-------|-------|--------|
| Article | Member | Article Account |
| Rounding | Main Debtor | Rounding Account |

# New bill / new entry due to manually adding transaction (to be implemented)

| What | Debit | Credit |
|-------|-------|--------|
| Article | Member | Article Account |
| Rounding | Main Debtor | Rounding Account |

# Modifying bill transaction (to be implemented)
- A set of correction entries must be created to cancel the previous entries.
- A new set of entries must be created.

# Import CAM

## Adding credits
| What | Debit | Credit |
|-------|-------|--------|
| Credits| Receiving Account |  Member |

## Paying bill
| What | Debit | Credit |
|-------|-------|--------|
| Article| Receiving Account |  Member |
| VAT | Receiving Account | Article VAT Account |
| Rounding | Rounding Account | Main Debtor |

# Add Credits Manually

| What | Debit | Credit |
|-------|-------|--------|
| Credits | Receiving Account |  Member |

# Cancel credits (to be implemented)
???

# Bill's actions
## Finalize
| What | Debit | Credit |
|-------|-------|--------|
| Credits | Member |  Main Debtor |

## Manual mark as paid
| What | Debit | Credit |
|-------|-------|--------|
| Article| Receiving Account |  Member |
| VAT | Receiving Account | Article VAT Account |
| Rounding | Rounding Account | Main Debtor |

## Cancel
| What | Debit | Credit |
|-------|-------|--------|
| Article| Article Account |  Member |
| Rounding | Rounding Account | Main Debtor |
| Credits| Main Debtor | Member |

## Replace
| What | Debit | Credit |
|-------|-------|--------|
| Article| Article Account |  Member |
| Rounding | Rounding Account | Main Debtor |
| Credits| Main Debtor | Member |

## Reminders (to be implemented)
Reminders are like replace:
- Create a set of correction entries to cancel previous entries.
- Create a new set of entries.