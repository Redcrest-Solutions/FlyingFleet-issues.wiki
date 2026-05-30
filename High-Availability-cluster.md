In some scenarios, downtime is simply not acceptable, and for those scenario an High Availability cluster can be an improvement. However it is important to note that even in that case a power cut in the data center, a network issue, or more catastrophic (like a fire) events can prevent operation. Therefore achiving a 100% reliable solution is never possible.

The High Availability cluster will require at least 3 nodes, which the software stack installed on all of them. The database will be replicated across the nodes, as well as all nodes will use a shared VIP (Virtual IP) which will be taken by the currently active node.

Upgrade of the software will be done one node at a time, ensuring that even during the upgrade process the system will continue to work.

While we can offer such setup in an hosted environement, most likely it will be safer and wiser to run it on premise on the customer data center. However this will require an access to the network from outside such that we can perform the upgrades.

Clearly this solution is not a standard solution and will have additional costs.
<!-- {"keywords": ["cluster","availability","ha"], "category": "technical" } -->