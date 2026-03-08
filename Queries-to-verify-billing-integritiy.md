```sql
select sum(Total) from bills where NewBillId is not null and VatAccountId=1 and Status in (3,4) and CreatedOn >= '2025-01-01' and CreatedOn < '2026-01-01';
```

```sql
select sum(Total) from bills where id in (select NewBillId from bills where NewBillId is not null and VatAccountId=1 and Status in (3,4) and CreatedOn >= '2025-01-01' and CreatedOn < '2026-01-01') and status in (1,2);
```

```sql
select sum(EndCounter-StartCounter) from aircraftlogs where id in (
select AircraftLogId from transactions where billid in (
select id from bills where NewBillId is not null and VatAccountId=1 and Status in (3,4) and CreatedOn >= '2025-01-01' and CreatedOn < '2026-01-01'));
```

```sql
select sum(Quantity) from transactions where BillId in (select ID from bills where NewBillId is not null and VatAccountId=1 and Status in (3,4) and CreatedOn >= '2025-01-01' and CreatedOn < '2026-01-01')
and AircraftLogId is not null
and ArticleId <> 10;
```

```sql
select sum(Quantity) from transactions where BillId in (
select id from bills where id in (select NewBillId from bills where NewBillId is not null and VatAccountId=1 and Status in (3,4) and CreatedOn >= '2025-01-01' and CreatedOn < '2026-01-01') and status in (1,2))
and AircraftLogId is not null
and ArticleId <> 10;
```

```sql
select sum(mx-mn) from
(select max(EndCounter) as "mx", min(StartCounter) as "mn",aircrafts.CallSign from aircraftlogs left join aircrafts on aircraftlogs.AircraftId = aircrafts.Id where DepartureTime >= '2025-01-01' and DepartureTime < '2026-01-01'
and AircraftId <> 1488 and AircraftId <> 3318 and AircraftId <> 72 and AircraftId <> 73
group by aircrafts.CallSign) as q1;
```

```sql
select max(EndCounter) as "mx", min(StartCounter) as "mn",aircrafts.CallSign from aircraftlogs left join aircrafts on aircraftlogs.AircraftId = aircrafts.Id where DepartureTime >= '2025-01-01' and DepartureTime < '2026-01-01'
and AircraftId <> 1488 and AircraftId <> 3318 and AircraftId <> 72 and AircraftId <> 73
AND FlightActivityTypeId in (1,7,11)
group by aircrafts.CallSign;
```

```sql
select sum(EndCounter-StartCounter) as "qt",aircrafts.CallSign from aircraftlogs left join aircrafts on aircraftlogs.AircraftId = aircrafts.Id where DepartureTime >= '2025-01-01' and DepartureTime < '2026-01-01'
and AircraftId <> 1488 and AircraftId <> 3318 and AircraftId <> 72 and AircraftId <> 73
AND FlightActivityTypeId in (1,7,11)
group by aircrafts.CallSign order by qt desc;
```
