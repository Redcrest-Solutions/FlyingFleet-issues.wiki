# New bill / new entry due to movement

## Direct
| What | Debit | Credit |
|-------|-------|--------|
| Article | Member | Article Account |
| Rounding | Main Debtor | Rounding Account |

## Using Credits
| What | Debit | Credit |
|-------|--------|--------|
| Article | Main Debtor| Member |
| Rounding | Rounding | Main Debtor | Rounding Account |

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