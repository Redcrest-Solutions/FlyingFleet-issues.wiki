```SQL
SELECT ImportPaymentId,Bills.VatAccountId, COUNT(Bills.Id) AS NbBils FROM ImportPaymentItems LEFT JOIN Bills ON Bills.Id=ImportPaymentItems.BillId WHERE BillId is not null
AND ImportPaymentId IN 
(SELECT ImportPaymentId FROM
(SELECT ImportPaymentId, COUNT(ImportPaymentId) AS Nb FROM
(SELECT ImportPaymentItems.ImportPaymentId, Bills.VatAccountId  FROM ImportPaymentItems LEFT JOIN Bills ON Bills.Id=ImportPaymentItems.BillId WHERE BillId is not null
GROUP BY ImportPaymentId, VatAccountId) AS Q1
GROUP BY ImportPaymentId) AS Q2
WHERE NB > 1)
GROUP BY ImportPaymentId, Bills.VatAccountId
```