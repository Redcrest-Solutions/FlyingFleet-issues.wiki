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
SIGN DE
Q: Client is a cash register?

```cs
// Create
var request = RestRequest(MiddleWareUrl + "/tss/" + tss + "/admin/auth", Method.Post);
request.AddJsonBody(new { admin_pin = adminPin });

// Update (set active)
request = new RestRequest(MiddleWareUrl + "/tss/" + tss + "/tx/" + txGuid, Method.Put);
request.AddJsonBody(new { state = "ACTIVE", client_id = "00000000-0000-0000-0000-000000000000" });

// Finish
request = new RestRequest(MiddleWareUrl + "/tss/" + tss + "/tx/" + txGuid, Method.Put);
            request.AddJsonBody(new
            {
                state = "FINISHED",
                client_id = "00000000-0000-0000-0000-000000000000",
                schema = new
                {
                    standard_v1 = new
                    {
                        order = new
                        {
                            line_items = new[] {
                                new { quantity = "1", text = "Beer", price_per_unit = "6.00" },
                                new { quantity = "1", text = "Coke", price_per_unit = "2.00" }
                            }
                        }
                    }
                }
            });
```
## Cancelling
SIGN DE
## Change Cash Inventory
## Closing Cash Register
DSFINVK DE