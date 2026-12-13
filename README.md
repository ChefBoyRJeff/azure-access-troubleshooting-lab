# Azure Access Troubleshooting Lab

A lab where I reproduce real "access denied" tickets in Azure and Microsoft Entra ID, diagnose them from the error and the evidence, and fix them with the least privilege that works. There are nine scenarios: RBAC at the wrong scope, locks, Azure Policy, a policy identity with no role, storage data plane access, a storage firewall, a Deny inherited from a management group, an Entra identity lifecycle, and a VM reading Key Vault with a managed identity. Every scenario goes symptom, hypothesis, diagnostics, evidence, root cause, fix, verification and prevention, with sanitized command output. It's lab work in my own subscription and a trial Entra tenant, done while studying for AZ-104.

> **Status:** all nine scenarios are done and torn down: Scenarios 1 to 6 on 11-01-2026, and 7, 8 and 9 on 11-04-2026. A read-only check on 12-09-2026 found all five resource groups, both lab management groups, the dynamic group and the administrative unit gone, and no soft-deleted Key Vaults ([check](docs/evidence/check-2026-12-09.txt)). The test user and its group are kept on purpose, so the baseline can be redeployed for a live demo.

## Read the error first

The first diagnostic step is the error code, because it tells you which control blocked the request. This table is what the nine scenarios taught me.

| Error | Blocked by | Does changing RBAC help? | Scenario |
|---|---|---|---|
| `AuthorizationFailed` | RBAC: who the caller is | Yes | [1](docs/scenario-1-wrong-scope-rbac.md), [4](docs/scenario-4-policy-remediation-identity.md), [5](docs/scenario-5-storage-data-plane.md) |
| `ScopeLocked` | A resource lock | No. Even an Owner is blocked | [2](docs/scenario-2-readonly-lock.md) |
| `RequestDisallowedByPolicy` | Azure Policy. The error names the assignment and its scope, which may be a management group | No. The request has to comply | [3](docs/scenario-3-policy-deny.md), [7](docs/scenario-7-management-groups-initiative.md) |
| `AuthorizationPermissionMismatch` | Storage data plane RBAC: a valid identity with no data role | Yes, a Storage ... Data role | [5](docs/scenario-5-storage-data-plane.md) |
| `AuthenticationFailed` / `NoAuthenticationInformation` | Authentication: the credential is invalid or missing | No. Fix the credential | [5](docs/scenario-5-storage-data-plane.md) |
| `AuthorizationFailure` | The storage firewall, which is checked before credentials | No. Fix the network rules | [6](docs/scenario-6-storage-firewall.md) |
| "Insufficient privileges to complete the operation" (Graph) | The admin's Entra directory role doesn't cover that user, for example because it's scoped to an administrative unit | No, it isn't Azure RBAC | [8](docs/scenario-8-entra-identity.md) |
| AADSTS `53003` | Conditional Access: sign-in worked, then a policy blocked it (here, in the wrong tenant) | No | [8](docs/scenario-8-entra-identity.md) |
| Key Vault `401` (`AKV10000`, `AKV10022`) | Authentication: no token, or a token for another service | No. Fix the token | [9](docs/scenario-9-keyvault-managed-identity.md) |
| Key Vault `403` `ForbiddenByRbac` ("Caller is not authorized") | Key Vault data plane RBAC | Yes, a Key Vault Secrets ... role | [9](docs/scenario-9-keyvault-managed-identity.md) |
| Key Vault `403` "Client address is not authorized" | The Key Vault firewall. Even an Owner is blocked | No. Fix the network rules | [9](docs/scenario-9-keyvault-managed-identity.md) |
| A timeout, with no HTTP code | The network path. Nothing reached the service | No. Fix the route (service or private endpoint) | [9](docs/scenario-9-keyvault-managed-identity.md) |
| `QuotaExceeded` on a VM create | Subscription quota for that VM family, which is separate from SKU availability | No. Pick another family or request quota | [9](docs/scenario-9-keyvault-managed-identity.md) |

## Architecture

```mermaid
flowchart TB
  USER["Lab Tester (test user)"] --> GRP["grp-lab-app-contributors"]
  subgraph SUB["Lab subscription"]
    subgraph APP["rg-access-lab-app"]
      VNET["vnet-access-lab"]
      NSG["Test NSGs"]
      STG["Storage account: reports container"]
      LOCK["CanNotDelete lock"]
      PDENY["Policy: require costCenter tag (Deny)"]
      PMOD["Policy: inherit costCenter tag (Modify)"]
      MI["Managed identity (policy assignment)"]
    end
    OTHER["rg-access-lab-other"]
  end
  GRP -->|Network Contributor| APP
  PMOD --- MI
  MI -->|Tag Contributor| APP
  GRP -->|Storage Blob Data Reader| STG
```

This is the baseline for Scenarios 1 to 6. `rg-access-lab-other` is the sibling group that a wrong-scope role assignment pointed at. Roles go to the group, not to the user. Scenario 7 added a management group hierarchy above the subscription, Scenario 8 used an Entra ID P2 trial, and Scenario 9 built its own VM, VNet and Key Vault. I always reproduce a problem as the affected user, from a separate Azure CLI profile, never as my admin account ([runbook](docs/runbooks/deploy-and-teardown.md)).

## RBAC, locks and policy (Scenarios 1 to 4)

My first test in Scenario 1 passed when it should have failed. The second CLI profile had cached my admin sign-in, and the Activity Log showed the real caller. Since then I confirm the identity before trusting any access test. The real cause was Contributor assigned to the wrong resource group. The fix was Network Contributor at the right scope, because the ticket only needed networking, and a negative test proved storage creation was still blocked.

Scenario 2 was a ReadOnly lock where CanNotDelete was meant. `ScopeLocked` means RBAC already allowed the request, so roles weren't the problem. I added CanNotDelete before removing ReadOnly, so the group was never unprotected. Scenario 3 was a Deny policy for a missing `costCenter` tag. The fix was a compliant request, not weaker governance.

In Scenario 4, a Modify policy's remediation failed because its managed identity had no role. The CLI doesn't grant one unless you pass `--role`. The definition declares Contributor, but the error showed the only failing action was `tags/write`, so I granted Tag Contributor and proved it with a successful remediation. What-if also caught that redeploying my Bicep would have removed the `costCenter` tag, because Bicep's `tags` property replaces tags rather than merging them.

## Storage: data plane and firewall (Scenarios 5 and 6)

In Scenario 5, the user had Reader and could see the storage account but not read the blob (`AuthorizationPermissionMismatch`). Owner and Reader are control plane roles. Reading blob data with Entra ID needs a data role, so I assigned Storage Blob Data Reader on the one container and proved writes were still blocked. Account keys bypass RBAC entirely, which is why Reader can't list them. Removing the unneeded Reader assignment hit the CanNotDelete lock, because a role assignment is itself a resource under that scope. With approval, I removed the lock, removed the assignment and put the lock back in one block. The Activity Log showed about 4 seconds without the lock.

In Scenario 6, the storage firewall allowed only the "office" IP, and the error was `AuthorizationFailure`, one word away from Scenario 5's error but a network problem. The firewall rejected even the account key. I allowed the caller's single IP. A redeploy showed that Bicep only manages what it declares: what-if predicted that undeclared firewall rules would survive, and the deployment confirmed it.

## Management groups and a policy initiative (Scenario 7)

I built `mg-lab` and `mg-lab-sandbox` above my subscription and assigned an initiative there: allowed locations for resources and resource groups, a required `costCenter` tag, and tag inheritance. I rolled it out with `DoNotEnforce` first, which showed exactly who a Deny would affect, then enforced it. The ticket was a Deny that nobody could find on the subscription. The subscription's assignment list didn't show it, but the error named the management group assignment. The fixes were compliant requests, exemptions (Waiver, with an expiry, for the tag policy only) for two Azure-managed resource groups, and a remediation task whose identity had Tag Contributor. The first full compliance evaluation took about 45 minutes, while enforcement was immediate. The baseline is in Bicep at management group scope.

## Entra identity lifecycle (Scenario 8)

On a free Entra ID P2 trial, I built one chain driven by the `department` attribute. A dynamic group scopes self-service password reset and assigns licenses, and a dynamic administrative unit limits a Helpdesk Administrator to Finance users. A new hire was missing from the group because their department said `FIN` and the rule needs `Finance`. Validate Rules against a known-good user proved it was the data, so I fixed the data, not the rule. Changing a user's department removed the group membership after 21 seconds and the license after 43 seconds, both logged as done by Microsoft services. I also invited a B2B guest with Reader on one resource group, and confirmed a tag write failed for them. The trial was canceled at teardown.

## Key Vault with a managed identity (Scenario 9)

A VM reads its database secret from Key Vault with a system-assigned managed identity, so there's no credential on the VM. The same request failed four ways, and each fix moved the error to the next layer:
1. A timeout from the private subnet, fixed with a Key Vault service endpoint and a vault firewall rule.
2. 401s for a missing token, a token issued for another service, and a tampered token.
3. A 403 `ForbiddenByRbac`, fixed with Key Vault Secrets User scoped to one secret. The read worked 30 seconds after the role assignment, and list and write stayed blocked.
4. A 403 "Client address is not authorized" that blocked me as Owner until my IP was allowed.

Recovering a deleted secret took 2 seconds and brought back the same value. The network, vault and role assignment are in Bicep, checked with what-if against the live lab.

## Azure Advisor (AZ-104 gap session)
A read-only pass through Advisor's 20 recommendations for my subscription (2 cost, 13 high availability, 5 operational excellence). Most high-availability items cost money a lab shouldn't spend. The ones worth acting on are a Key Vault API version that's being retired, two private DNS zones linked to nothing, and a free Service Health alert.

Details: [docs/advisor-review.md](docs/advisor-review.md).

## Cost and security

The whole lab cost $0.04 in actual charges, and all of it was about 25 minutes of Scenario 9's VM (Cost Management, 10-01-2026 to 12-09-2026, [check](docs/evidence/check-2026-12-09.txt)). Scenario 8's Entra ID P2 trial had recurring billing turned off and was canceled at teardown. Resource groups, VNets, NSGs, RBAC, locks, policy, managed identities and test users have no charge.

Evidence is sanitized: subscription, tenant and object IDs are replaced with `<guid>`, and real domains with `contoso.onmicrosoft.com`. No credentials or parameter files with real IDs are committed. Roles were assigned to groups and managed identities, at the narrowest scope and with the narrowest built-in role that worked. On 12-09-2026 I removed my own elevated access (User Access Administrator at the root scope). The removal script checked that it was the only assignment of its kind for my account and that my Owner role on the subscription stayed in place ([evidence](docs/evidence/elevated-access-removed-2026-12-09.txt)).

## Repository layout

| Path | Contents |
|---|---|
| `main.bicep`, `modules/workload.bicep` | Subscription-scope baseline: tagged resource groups, VNet, private storage account with a `reports` container |
| `governance/lab-baseline.bicep` | Scenario 7: initiative, assignment and least-privilege policy identity, at management group scope |
| `keyvault/kv-secret-access.bicep` | Scenario 9: private subnet with a Key Vault service endpoint, RBAC vault with firewall rules, a role assignment on one secret |
| `docs/scenario-*.md` | One write-up per scenario, each linking its evidence |
| `docs/advisor-review.md` | AZ-104 gap session: Azure Advisor recommendations reviewed |
| `docs/runbooks/` | [Deploy, test and tear down](docs/runbooks/deploy-and-teardown.md) |
| `docs/evidence/` | Sanitized command output for every scenario |
| `docs/interview-guide.md` | [Live demo script, walkthrough and interview questions](docs/interview-guide.md) |

## Limitations

- The scenarios' misconfigurations, role assignments, locks, policy assignments and firewall rules were made with the CLI, not in Bicep.
- Scenario 8 was built in the portal and with Microsoft Graph calls, because Entra objects aren't Bicep resources. Reproducing it needs a P1 or P2 license or another trial.
- Scenario 9's Bicep covers the network, vault and role assignment but not the VM or the secret value. It was checked with what-if, not deployed.
- The misconfigurations were deliberate, so this shows diagnosis technique, not handling a surprise outage.

Every user, group and piece of data in this lab is a test object, and everything ran in my own subscription and trial tenant.
