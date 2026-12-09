# Deploy, test and tear down

[Back to the README](../../README.md)

How to deploy the baseline, test as the affected user, and tear it all down. Each scenario's own setup (the deliberate misconfiguration) is in its scenario page.

## Deploy the baseline

Prerequisites: Azure subscription, [Azure CLI](https://learn.microsoft.com/cli/azure/install-azure-cli), Bicep (`az bicep install`), and permission to create resource groups, role assignments, and policy assignments.

```powershell
az login
az deployment sub what-if --location eastus --template-file main.bicep
az deployment sub create  --location eastus --template-file main.bicep
```

The baseline creates the two resource groups and the VNet, all tagged `project`, `environment`, `owner`, and `costCenter`. The test user, group, roles, lock, and policies for each scenario are created with the CLI commands documented in the scenario files, because each scenario starts from a deliberate misconfiguration.

## Test as a second identity

Access problems must be reproduced as the affected user, not as an admin. The lab uses a separate Azure CLI profile:

```powershell
$env:AZURE_CONFIG_DIR = "$HOME\.azure-labtester"
az login --tenant <tenant-id> --allow-no-subscriptions --use-device-code
az account show --query user.name -o tsv   # Must show the test user before any test
```

Sign in through a private browser window so an existing admin session isn't reused.

## Tear down

> Executed 11-01-2026 ([evidence](../evidence/teardown-2026-11-01.txt)): removed `lock-nodelete-app`, removed the two role assignments scoped to `rg-access-lab-app` (Network Contributor for `grp-lab-app-contributors`, Tag Contributor for the policy's managed identity), then deleted `rg-access-lab-app` and the empty `rg-access-lab-other`. Kept on purpose: the Entra group and test user (free, needed to redeploy the demo). The last three commands below weren't run.
>
> The lock must be removed first, or the resource group deletion fails with `ScopeLocked`.

```powershell
$rgId = az group show --name rg-access-lab-app --query id -o tsv
az lock delete --name lock-nodelete-app --resource-group rg-access-lab-app
az policy assignment delete --name inherit-costcenter-tag --scope $rgId
az policy assignment delete --name require-costcenter-tag --scope $rgId
az group delete --name rg-access-lab-app   --yes
az group delete --name rg-access-lab-other --yes
az ad group delete --group grp-lab-app-contributors
az ad user delete --id labtester@<your-tenant>.onmicrosoft.com
Remove-Item "$HOME\.azure-labtester" -Recurse
```
