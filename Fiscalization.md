```mermaid
graph TD;
  a(Open Cash Register)-->b(Enter Start Cash)
  b-->c{Operation Type}
  c-->d(Sale)
  c-->e(Cancelling)
  c-->f(Change Cash Inventory)
  d-->g{More entry}
  e-->g
  f-->g
  g-->|No| h(Closing Cash Register)
  g-->|Yes| b
```

## Open Cash Register
## Enter Start Cash
## Sale
## Cancelling
## Change Cash Inventory
## Closing Cash Register