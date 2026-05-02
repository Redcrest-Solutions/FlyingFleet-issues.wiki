```SQL
SELECT ImportPaymentItems.ImportPaymentId, Bills.Id  FROM ImportPaymentItems LEFT JOIN Bills ON Bills.Id=ImportPaymentItems.BillId
LEFT JOIN ImportPayments ON ImportPayments.Id = ImportPaymentItems.ImportPaymentId WHERE BillId is not null AND Bills.VatAccountId <> ImportPayments.VatAccountId
```

<!-- {"keywords": ["query"], "category": "special queries" } -->