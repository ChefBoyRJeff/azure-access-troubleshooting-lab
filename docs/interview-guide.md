# Interview guide

How I talk about this project in an interview. It's a lab I built in my own Azure subscription and a trial Entra tenant while studying for AZ-104, so I call it lab or project experience, not production work. Every scenario page links its evidence in [`evidence/`](evidence/).

## The 30-second version
I built a lab that reproduces real "access denied" tickets in Azure and Entra ID, nine scenarios in all: a role at the wrong scope, the wrong lock type, a Deny policy, a policy identity with no role, a user who could see a storage account but not read it, a storage firewall, a Deny inherited from a management group, a new hire missing from a dynamic group, and a VM that couldn't read its Key Vault secret. For each one I captured the error, diagnosed it from evidence, fixed it with the least privilege that worked, proved the fix with a negative test, and wrote it up. The main skill is triage: the error code tells you which control blocked the request, so you don't change roles when the problem is a lock, a policy, a firewall or a credential.

## 3-5 minute walkthrough
Problem (30 s). "Access denied" has many different causes in Azure, and each needs a different fix. Changing roles won't fix a lock, a policy denial or a firewall.

Setup (45 s). Two resource groups (one deliberately the "wrong" one), a test user in a group, a CanNotDelete lock, a Deny and a Modify policy with a managed identity, and a private storage account, deployed with subscription-scope Bicep. Later scenarios added a management group hierarchy, an Entra ID P2 trial, and a VM with a managed identity and a Key Vault. I always reproduce as the affected user, from a separate CLI profile.

One scenario in depth (2 min). Pick by audience:
- Scenario 4: the policy definition declares Contributor, but the error showed the only failing action was `tags/write`. I granted Tag Contributor at resource group scope and proved it with a successful remediation.
- Scenario 5: Owner and Reader don't grant blob access. I fixed it with Storage Blob Data Reader on one container and proved writes were still blocked.
- Scenario 9: the same request failed four ways in a row. A timeout (network path), a 401 (wrong token), a 403 `ForbiddenByRbac` (no role), and a 403 "Client address is not authorized" (the vault firewall). Each fix moved the error to the next layer.

What went wrong (45 s). My first test passed when it should have failed, because it ran as my admin account. The Activity Log showed the real caller. Now I confirm the identity before trusting any access test.

Close (15 s). Read the error first. It names the control, and usually the scope and the identity too.

## Live demo (about 5 minutes, nothing changes)
The demo needs the baseline, the test user's role, the lock and the policy in place. Everything was torn down on 11-01-2026, so redeploy first with the [runbook](runbooks/deploy-and-teardown.md) and the scenario pages.

Every demo below produces an error and changes nothing.

### Setup

Admin terminal:

```powershell
$st = "<your-storage-account-name>"
az account show --query user.name -o tsv
az lock list -g rg-access-lab-app --query "[].{name:name, level:level}" -o table
```

Confirm `lock-nodelete-app` (CanNotDelete) is listed before Demo B.

Lab Tester terminal:

```powershell
$env:AZURE_CONFIG_DIR = "$HOME\.azure-labtester"
$st = "<your-storage-account-name>"
az account show --query user.name -o tsv
```

Say: "First, I confirm which identity I'm testing as. My first test in this lab gave a false pass because it ran as admin."

### Demo A: Wrong scope (Lab Tester)

```powershell
az group show -n rg-access-lab-other
```

Expected: `AuthorizationFailed`. Say: "The error gives me who, what action, and which scope. The user's group only has roles on the app resource group, and RBAC only inherits downward."

### Demo B: A lock overrides RBAC (admin, Owner)

```powershell
az network nsg delete -g rg-access-lab-app -n nsg-ticket-2
```

Expected: `ScopeLocked`. Only run this if Setup showed the lock. Say: "I'm Owner and still blocked. ScopeLocked means RBAC already allowed it, so changing roles won't help."

### Demo C: Policy Deny (Lab Tester)

```powershell
az network nsg create -g rg-access-lab-app -n nsg-demo
```

Expected: `RequestDisallowedByPolicy`. Say: "This user has permission; the request just doesn't meet a requirement. The fix is a compliant request with the costCenter tag, not weaker governance." Don't run it with the tag during a demo: the lock would keep the new NSG until teardown.

### Demo D: Control plane vs. data plane

Admin (Owner):

```powershell
az storage blob download --account-name $st -c reports -n report-q3.txt -f "$env:TEMP\demo.txt" --auth-mode login --overwrite
```

Expected: a permissions error listing Storage ... Data roles. Say: "Owner manages the account, but blob data is a separate permission system."

Lab Tester: run the same command. Expected: success. Say: "The test user has only Storage Blob Data Reader on one container, and can read the file that Owner can't."

### Demo E: Authentication vs. authorization (either terminal)

```powershell
$url = "https://$st.blob.core.windows.net/reports/report-q3.txt?sv=2023-11-03&sr=b&sp=r&st=2026-10-20T00:00:00Z&se=2026-10-21T00:00:00Z&spr=https&sig=" + ("A" * 43) + "%3D"
try { Invoke-WebRequest -Uri $url -UseBasicParsing -ErrorAction Stop } catch { $_.ErrorDetails.Message }
```

Expected: `AuthenticationFailed`. Say: "Azure doesn't know who I am, because the credential is invalid. That's authentication. Demo D was authorization: Azure knew exactly who I was and said no."

## 10-minute deep dive (pick by audience)
| Minutes | Topic | Show |
|---|---|---|
| 0-2 | The triage model: each error code and the control behind it | README triage table |
| 2-4 | Scenario 1: wrong scope, `--include-groups`, the false-pass test, and how the Activity Log proved the caller | [Scenario 1](scenario-1-wrong-scope-rbac.md) |
| 4-6 | Scenario 5: control vs. data plane, keys bypass RBAC, the lock blocking removal of a role assignment, the 4-second unprotected window | [Scenario 5](scenario-5-storage-data-plane.md) |
| 6-8 | Scenario 7 or 9: an inherited Deny from a management group, or the four layers of a Key Vault failure | [Scenario 7](scenario-7-management-groups-initiative.md), [Scenario 9](scenario-9-keyvault-managed-identity.md) |
| 8-9 | IaC and drift: Bicep tags replace tags; undeclared firewall rules survive | [Scenario 4](scenario-4-policy-remediation-identity.md), [Scenario 6](scenario-6-storage-firewall.md) |
| 9-10 | What I'd change for production | Below |

## Problems worth telling (situation, action, result)
| Story | What happened | What I did | Result |
|---|---|---|---|
| A test that passed when it should have failed | Scenario 1's "can't create anything" test succeeded | Queried the Activity Log: the caller was my admin account, because the second CLI profile had cached the admin sign-in | Device-code sign-in in a private window; I now confirm the identity before every test ([Scenario 1](scenario-1-wrong-scope-rbac.md)) |
| A lock that blocked removing access | Removing an unneeded role assignment failed with `ScopeLocked`, even as Owner | Worked out that a role assignment is a resource under the scope, so CanNotDelete covers it | Removed the lock, the assignment and recreated the lock in one approved block; the Activity Log showed about 4 s unprotected ([Scenario 5](scenario-5-storage-data-plane.md)) |
| A Deny nobody could find | Resource group creation denied, with no policy on the subscription | Read the error's assignment scope: a management group two levels up; the subscription's assignment list didn't show it | Compliant requests, exemptions with an expiry for Azure-managed groups ([Scenario 7](scenario-7-management-groups-initiative.md)) |
| Data, not the rule | A new Finance hire wasn't in the dynamic group | Validate Rules against a known-good user showed `department = FIN` | Fixed the data; one attribute change later removed the group in 21 s and the license in 43 s ([Scenario 8](scenario-8-entra-identity.md)) |
| Four errors for one request | The VM couldn't read its secret | Peeled it layer by layer: timeout, 401, 403 `ForbiddenByRbac`, 403 "Client address" | Service endpoint and firewall rule, Key Vault Secrets User on one secret; 200 thirty seconds after the role ([Scenario 9](scenario-9-keyvault-managed-identity.md)) |

## Design decisions and trade-offs
| Decision | Alternative | Why |
|---|---|---|
| Roles assigned to a group | Directly to the user | Easier to audit and remove; matches how organizations manage access |
| Network Contributor (Scenario 1) | Contributor | Ticket only needed networking; negative test proved storage creation was blocked |
| Add CanNotDelete before removing ReadOnly (Scenario 2) | Remove first | The resource group was never left unprotected |
| Compliant request (Scenario 3) | Exemption or Audit mode | Fixes the ticket without weakening the finance control |
| Tag Contributor (Scenario 4) | Contributor, as declared | The failing action was only `tags/write`; tested before closing |
| Container-scoped data role (Scenario 5) | Account-scoped, or a SAS | Read-only, limited to where the data lives, tied to a person |
| `allowSharedKeyAccess: true` | `false` | Kept to demonstrate the key path; would be `false` in production |

## Questions I expect

### Triage, RBAC, locks and policy
**Q: A user says they can't access a resource. Walk me through it.**
Confirm the affected identity, then read the error code: it tells me whether it's authentication, RBAC, a lock, or a policy. For RBAC, list role assignments including group membership and check the scope. For storage, check whether a data-plane role is needed. Remember that changes take a few minutes and may need a fresh sign-in.

**Q: What's the difference between authentication and authorization?**
Authentication is who you are; authorization is what you're allowed to do. In my lab, a fake SAS signature returned `AuthenticationFailed`, while a valid user without a data role returned `AuthorizationPermissionMismatch`. Different problems, different fixes.

**Q: Why can't an Owner read a blob?**
Owner is a control-plane role. Reading blob data with Entra ID needs a data-plane role like Storage Blob Data Reader. Owner can still reach the data indirectly by listing account keys, which bypass RBAC. That's why production often disables shared key access.

**Q: When would you use a lock, a policy, or RBAC?**
RBAC controls who can act. Policy controls what configurations are allowed. Locks protect resources from deletion or change, even for Owners. In Scenario 5, I found a CanNotDelete lock also blocks deleting role assignments in its scope.

**Q: How do you choose the right role?**
Start from the failing action in the error, pick the narrowest built-in role that covers it at the narrowest scope, and prove it with a negative test. In Scenario 4, the definition said Contributor, but Tag Contributor was enough.

**Q: What happens to existing resources when you assign a Deny policy?**
Nothing is deleted. They're marked non-compliant, and future updates to them without the required tag are denied. To fix them automatically, use a Modify policy with a remediation task, whose managed identity needs a role.

**Q: How did infrastructure as code interact with your manual fixes?**
Bicep tags replace existing tags, so redeploying the original template would have removed the costCenter tag the Modify policy inherits from. What-if showed the removal before deployment, and I fixed the template before redeploying.

### Management groups and a policy initiative (Scenario 7)
Numbers to quote (from the evidence): Lab Tester could read the subscription and 7 resource groups via one Reader assignment two levels up; the first full compliance evaluation took about 45 minutes; the remediation task took about 17 minutes with ReEvaluateCompliance; enforcement of the new assignment and of the exemption was immediate.

**Q: A deployment fails with RequestDisallowedByPolicy, but the subscription has no matching policy. Where do you look?**
In the error first: it names the assignment and its scope. In my lab the scope was `/providers/Microsoft.Management/managementGroups/mg-lab`. Then I'd check the management group hierarchy above the subscription. Listing the subscription's own assignments didn't show the inherited one.

**Q: Why did your initiative include both 'Allowed locations' and 'Allowed locations for resource groups'?**
Plain *Allowed locations* doesn't evaluate resource groups. My West US resource group was denied by the resource-group version.

**Q: Exemption or exclusion?**
An exclusion (`notScopes`) removes the scope from evaluation entirely and leaves no record. An exemption keeps it evaluated, reports it as Exempt with a category (Waiver or Mitigated), a reason and an expiry, and can target one policy inside an initiative. I used exemptions for the two Azure-managed resource groups, only for the tag policy, so the location rules still applied to them.

**Q: Your Modify policy doesn't fix existing resources. Why?**
Modify changes requests at create or update time. Existing resources need a remediation task, which runs as the assignment's managed identity, so that identity needs a role that covers the write. Tag Contributor was enough. I also ticked re-evaluate first, because the initial scan hadn't reached the resource yet, and Microsoft doesn't support that option at management-group scope.

**Q: How would you roll out a new Deny policy across 50 subscriptions safely?**
Assign it at the management group with `DoNotEnforce`, read compliance to see who would be affected, fix or exempt with an expiry, communicate, then switch to enforced. Keep it in code with pinned definition versions.

### Entra identity lifecycle (Scenario 8)
Numbers to quote (from the evidence): first members joined the dynamic group 0.6 min after it was created; a department change removed the group membership after 21 s and the license after 43 s, logged as Microsoft services; 3 of 3 Finance members licensed through the group at the first check; Lab Tester reset a password inside the administrative unit and was denied outside it.

**Q: A new hire isn't getting access that comes from a dynamic group. How do you troubleshoot?**
I'd rule out processing delay first. In my lab other users had joined within a minute, so that was unlikely. Then I'd compare the user's attribute values with the rule, and run the portal's Validate Rules on the user next to a known-good user. It showed `department = FIN` against a rule needing `Finance`. I fixed the source data instead of widening the rule, and recommended a picklist at the source so it can't recur.

**Q: SSPR worked for a user without a license. Is that a problem?**
Yes, it's a compliance problem rather than an outage. Microsoft documents that some tenant features can't block unlicensed users, but a license is still required for anyone meant to benefit. I closed it with group-based licensing on the same dynamic group, so the license and the SSPR scope follow the same attribute.

**Q: How do you prove the leaver process works?**
Change the attribute and read the audit log. In my lab, moving a user from Finance to Sales produced *Remove member from group* after 21 seconds and *Change user license* after 43 seconds, both initiated by Microsoft services, with no manual step. A password reset attempt by an out-of-scope user was refused with the reason *"not a member of the password reset users group."*

**Q: How would you let a Finance help desk reset only Finance passwords?**
An administrative unit containing the Finance users (dynamic, on the same attribute), with Helpdesk Administrator assigned at the AU's scope rather than tenant-wide. In my lab the delegated admin reset a Finance user's password and got *Insufficient privileges* for a Sales user. The portal only allowed the scoped assignment once the delegated admin had their own P1/P2 license.

**Q: A contractor needs read access to one project in Azure. What do you set up?**
A B2B guest invitation, so they sign in with their own account and I never manage a password, plus Reader on that one resource group. I verified it from the guest's side: read worked, and a tag write failed with `AuthorizationFailed`. One thing I learned: redemption can overwrite the guest's display name, so look guests up by object ID, not by name.

**Q: Authentication or authorization: 'Your sign-in was successful but you don't have permission', error 53003?**
Authentication succeeded; Conditional Access then blocked it, so it's a policy decision, not a credential problem. In my case the portal had picked the wrong tenant, where I'm a guest and the device wasn't registered. A tenant-specific URL fixed it.

### Key Vault with a managed identity (Scenario 9)
Numbers to quote (from the evidence): IMDS token issued even from the private subnet; the vault call timed out (curl exit 28); 200 thirty seconds after the role assignment; list and write still 403 `ForbiddenByRbac`; a deleted secret recovered in 2 seconds with the same value; final what-if 1 modify (noise) and 2 no change; total cost under $0.05.

**Q: An app on a VM can't read a Key Vault secret. How do you troubleshoot?**
Look at the failure type first. A timeout with no HTTP code is the network path. In my lab it was a private subnet with no route, fixed with a Key Vault service endpoint and a vault firewall rule for that subnet. A 401 is the token: missing, wrong audience or invalid. A 403 "Caller is not authorized" is RBAC: the identity needs a Key Vault data role. A 403 "Client address is not authorized" is the vault firewall. Then I check from the VM itself, through Run Command, not from my laptop, because my laptop is a different network and identity.

**Q: What's the difference between a 401 and a 403?**
401 is authentication: the service can't trust who you are. I got it with no token (`AKV10000`), with a token issued for Azure Resource Manager instead of Key Vault (`AKV10022: Invalid audience`), and with a tampered token. 403 is authorization: it knows who you are and says no, either RBAC (`ForbiddenByRbac`) or the firewall.

**Q: Why use a managed identity instead of a service principal secret?**
There's nothing to store, rotate or leak. The VM asks the local metadata endpoint for a token, and Azure handles the credential. It doesn't remove the need for authorization: the identity still needed a role, and I scoped it to one secret.

**Q: Why can't an Owner read secrets?**
With the RBAC permission model, Owner is control plane only: it manages the vault, not its contents. Reading or writing secrets needs a data role like Key Vault Secrets Officer or Secrets User. A firewall can still block even then, as it did for me.

**Q: Service endpoint or private endpoint?**
A service endpoint is free and needs no DNS changes; traffic goes over the Microsoft backbone and the vault firewall can allow the subnet, but the vault keeps its public IP. A private endpoint gives the vault a private IP in your VNet and lets you disable public access completely, at a small hourly cost and with private DNS to manage. I used a service endpoint here and a private endpoint for storage in another project.

**Q: Someone deleted a secret. What happens?**
With soft delete, it's recoverable for the retention period, which I set to 7 days. The name is reserved meanwhile: creating a new secret with the same name returned Conflict. I recovered it, it came back with the original value in about 2 seconds, and the VM's secret-scoped role still worked without re-granting.

## Practice (answer out loud, without notes)
Each answer is about 45-60 seconds spoken.

1. A user says they can't access a storage account. Walk me through your first three steps.
2. The error is `AuthorizationPermissionMismatch`, but the user says their manager gave them Contributor on the storage account yesterday.
3. You need to remove a role assignment, but the delete fails with `ScopeLocked`. You're an Owner.
4. A Modify policy's remediation failed with `Forbidden` on `tags/write`. The definition says the identity needs Contributor.
5. Someone fixes tags manually in the portal, and a week later a Bicep redeploy removes them again.

### Model answers
**1. A user says they can't access a storage account. Walk me through your first three steps.**
"First, I confirm who's affected and reproduce it as that user, not as myself. In my lab, a test once passed only because it ran as my admin account, and the Activity Log showed the real caller. Second, I read the exact error code. `AuthenticationFailed` means a bad credential. `ScopeLocked` or `RequestDisallowedByPolicy` mean RBAC isn't the problem. `AuthorizationPermissionMismatch` on storage means they're signed in but missing a data role. Third, I list their role assignments including group membership, check each scope against where the data lives, and for blob access look specifically for a Storage Blob Data role, because Owner, Contributor, and Reader don't cover data. If I grant something, I have them sign in again before closing the ticket."

**2. The error is `AuthorizationPermissionMismatch`, but the user says their manager gave them Contributor on the storage account yesterday.**
"Contributor is a management-plane role: it manages the account but doesn't grant blob data access through Entra ID. It does include listing the account keys, so a key-based request would actually work, but I wouldn't recommend that. A key bypasses RBAC, can't be traced to a person, and gives full access to every container. I'd confirm the caller's identity and how they're authenticating, ask whether they need to read or also write, and assign Storage Blob Data Reader or Contributor on the specific container. Then I'd have them retest after a fresh sign-in, and flag the account-level Contributor for removal if it was only granted for this."

**3. You need to remove a role assignment, but the delete fails with `ScopeLocked`. You're an Owner.**
"`ScopeLocked` means a resource lock blocked it, and locks override RBAC, so being Owner doesn't help. A role assignment is itself a resource stored under that scope, so a CanNotDelete lock on the resource group blocks deleting it. I'd check locks at the target and every parent scope, confirm the lock type, and get approval for the change. Then I'd remove the lock, delete the assignment, and recreate the lock in one block, and verify both the assignments and the lock afterward. In my lab, the Activity Log showed the resource group was unprotected for about 4 seconds. Only roles with lock permissions, like Owner or User Access Administrator, can do this, so a Contributor would need to escalate."

**4. A Modify policy's remediation failed with `Forbidden` on `tags/write`. The definition says the identity needs Contributor.**
"The error names the exact failing action, `tags/write`, and the identity's object ID. I'd confirm that ID matches the policy assignment's managed identity, then check its roles. In my lab it had none, because the CLI doesn't grant one unless you pass `--role`. The definition declares Contributor, but the only action needed was `tags/write`, so I granted the built-in Tag Contributor at resource group scope. I created a new remediation task, since a failed one can't be restarted, and both resources were tagged. A custom role wasn't needed because a built-in role already covered it."

**5. Someone fixes tags manually in the portal, and a week later a Bicep redeploy removes them again.**
"That's configuration drift: the fix was made outside the source of truth. In Bicep, the `tags` property replaces a resource's tags rather than merging them, so any tag not in the template is removed on redeploy. I'd put the fix into the template, standardize tags through a shared parameter or module, and deploy only through a pipeline that runs what-if on every pull request. In my lab, what-if showed the `costCenter` tag being removed before anything was deployed, so I fixed the template first. Azure Policy adds a safety net: Deny to require tags on new resources, and Modify with remediation to fix existing ones."

## What I'd change for production
- Define role assignments, locks, and policy assignments in Bicep so access changes are reviewed in code
- Set `allowSharedKeyAccess: false` on storage accounts so keys and account SAS can't bypass RBAC
- Roll out Deny policies in stages (`DoNotEnforce` or Audit first) with notice to users
- Use Privileged Identity Management for just-in-time admin access instead of standing Owner
- Run what-if in a CI pipeline on every pull request
- Schedule access reviews to catch stale or over-broad assignments

## Honest limits
- Say "in my lab" or "in this project," never "in production" or "at work."
- The misconfigurations were deliberate, so this shows diagnosis and remediation technique, not handling a live outage.
- Some theories are labeled as hypotheses in the scenario pages; present them that way.
- Scenario 7: The management group hierarchy and the subscription move were done in the portal, not in code, because a tenant-scope deployment needs deploy rights at the root. The cause of a second role assignment on the policy identity is a hypothesis (a portal edit granting the definition's Contributor), not confirmed.
- Scenario 8: This was built on a trial tenant with test users, not an HR-provisioned directory, so "HR data" was edited by hand. The *"I accepted but can't see anything"* guest ticket wasn't reproduced. Whether denied writes ever reach the Activity Log is an unconfirmed finding: none appeared within about 20 minutes. The portal's permission banner for administrative units was resolved by licensing the admins, but I didn't separately test which account's license the portal was checking.
- Scenario 9: The VM was tested only through Run Command, not a real application. The VM and the secret value aren't in the Bicep, and the template was checked with what-if rather than deployed. The admin's laptop was allowed through the firewall with a /32 rule during the lab, which wouldn't be the production pattern.

## AZ-104 objectives this covers
| Domain | Objective |
|---|---|
| Manage Azure identities and governance | Manage built-in Azure roles; assign roles at different scopes; interpret access assignments |
| Manage Azure identities and governance | Implement and manage Azure Policy; configure resource locks; apply and manage tags; manage resource groups |
| Manage Azure identities and governance | Manage management groups; assign RBAC and policy at management-group scope; policy initiatives, exemptions and remediation tasks |
| Manage Azure identities and governance | Create users and groups |
| Manage Azure identities and governance | Manage user and group properties; manage licenses in Microsoft Entra ID (group-based); manage external users; configure self-service password reset; administrative units and dynamic membership |
| Deploy and manage Azure compute resources | Create a VM; configure a managed identity; choose a VM size within quota |
| Implement and manage virtual networking | Configure service endpoints; private subnets (no default outbound access) |
| Deploy and manage Azure compute resources | Interpret, modify, and deploy Bicep files |
| Implement and manage storage | Create and configure storage accounts; create and configure a container in Azure Blob Storage; manage access keys; configure Azure Storage firewalls and virtual networks |
