# AZ-104 gap session: reading Azure Advisor

[Back to the README](../README.md)

12-11-2026 · Status: read only, nothing changed · Scope: my whole lab subscription · Evidence: [`gaps-01-advisor.txt`](evidence/gaps-01-advisor.txt)

## Why I did it

Advisor was the last governance item in my AZ-104 coverage review that I hadn't used. It's a read-only check, so it goes with this repo's governance scenarios. I listed the existing recommendations with the CLI (`az advisor recommendation list`, without asking for a refresh) and went through each one.

## What it found

20 recommendations: **2 Cost, 13 High availability, 5 Operational excellence**, none for Security or Performance. Most are for my Larkspur platform resources, not the AZ-104 labs.

| Recommendation | Resources | My take |
|---|---|---|
| Review unlinked private DNS zones (Cost, preview) | `privatelink.database.windows.net`, `privatelink.vaultcore.azure.net` in `rg-lark-data` | Worth checking. A zone that isn't linked to any VNet resolves nothing. I'd confirm no private endpoint relies on them before deleting |
| Zone-redundant storage, App Service Standard tier, minimum 2 instances, zone-supported plan, zone-redundant SQL | Larkspur storage accounts, the queue receiver's plan, the SQL database | Known trade-offs. Each one costs more every month, and a lab with a $5 budget doesn't need zone redundancy |
| Key Vault API versions before 2026-02-01 are being retired | `kv-lark-...` in `rg-lark-data` | The one with a deadline. The fix is in the templates that deploy the vault (a newer API version), not in the portal |
| Use NAT gateway for outbound | 5 VNets: the hub-spoke lab's three and the CI/CD lab's dev and prod | Not for a lab. A NAT gateway has an hourly charge, and nothing in the hub-spoke subnets needs outbound access (default outbound is turned off there) |
| Create a Service Health alert | The subscription | Free and quick. An activity log alert on Service Health events, sent to an existing action group |
| Manage VNets with IP Address Manager | The three hub-spoke VNets, plus the subscription | Not needed at this size; my address plan is in the hub-spoke Bicep |

## What I learned

- Advisor is advice, not enforcement. Policy (Scenarios 3, 4 and 7) blocks or fixes things; Advisor only points at them, and many of its high-availability items cost money a lab shouldn't spend.
- The dates matter. Some recommendations hadn't been updated since October; the list I read wasn't a fresh scan.
- The budgets section in the same evidence file showed every lab budget well under its limit that morning (the AZ-104 budget at $0.84 of $10).

## Limitations

- I didn't act on any recommendation as part of this session, and didn't dismiss or postpone any. Those are separate changes in the repos that own the resources.
- No Advisor alerts or digests were set up.
