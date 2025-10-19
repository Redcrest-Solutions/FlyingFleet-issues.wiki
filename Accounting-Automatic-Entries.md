Flying Fleet will keep track of internal accounting events, like new bills, finalizing bill, receiving payments and more. All those internal events will be reflected in the accounting journal automatically using the following logic.

Debit / credit are meant to be an account, which could be either taken from the account plan or a debitor/creditor account which will not appear in the balance sheet.

# New bill / new entry due to movement

| What | Debit | Credit |
|-------|-------|--------|
| Article | Member | Article Account |
| Rounding | Main Debtor | Rounding Account |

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