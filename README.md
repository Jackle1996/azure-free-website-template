# Azure template: host a website for free

Template for a static website on the Azure Static Web Apps Free plan. Two Azure policies make sure that nothing can be created on the account that costs money.

A Pay-as-you-go subscription on Azure has no spending limit. Whatever you create is billed, with no upper bound. This template builds the guard itself: only a Static Web App on the Free plan is allowed, Azure denies everything else.

## Contents

| Path | Content |
| --- | --- |
| `site/index.html` | Placeholder page. Your website goes here. |
| `infra/policy/allowed-resource-types.params.json` | Parameters for policy 1: only Static Web Apps are allowed. |
| `infra/policy/swa-free-plan-only.rules.json` | Rule for policy 2: only the Free plan is allowed. |

There is no workflow file for GitHub Actions on purpose. Azure creates it in step 3.

## Requirements

- An Azure account with a Pay-as-you-go subscription.
- The role Owner or Resource Policy Contributor on that subscription. If you created the subscription yourself, you are its Owner.
- A GitHub account.
- The [Azure CLI](https://learn.microsoft.com/en-us/cli/azure/install-azure-cli).

**Important:** The guard applies to the whole subscription. Use a separate subscription that holds nothing else. After step 1 you cannot create anything there except a Static Web App on the Free plan.

## Step 1: Set up the guard

Set up the guard before you create anything. A policy only checks resources that are created or changed. It leaves existing resources as they are.

| # | Policy | What it denies |
| --- | --- | --- |
| 1 | Allowed resource types (built into Azure) | every resource type except `Microsoft.Web/staticSites` |
| 2 | Static Web Apps: Free plan only (custom) | a Static Web App on any plan other than Free |

You need both. Free and Standard are the same resource type, so policy 1 alone lets the Standard plan through.

The following commands are for PowerShell. Sign in:

```powershell
az login
```

Select the subscription:

```powershell
az account set --subscription "<name of your subscription>"
```

Change to the folder with the policy files:

```powershell
cd infra/policy
```

Store the subscription as the scope:

```powershell
$scope = "/subscriptions/$(az account show --query id -o tsv)"
```

Assign policy 1:

```powershell
az policy assignment create --name "allow-only-static-web-apps" --display-name "Allow only Static Web Apps" --policy "a08ec900-254a-4555-9bf5-e42af04b5c5c" --scope $scope --params "@allowed-resource-types.params.json"
```

Create policy 2:

```powershell
az policy definition create --name "swa-free-plan-only" --display-name "Static Web Apps: Free plan only" --description "Denies Static Web Apps on any plan other than Free." --mode Indexed --rules "@swa-free-plan-only.rules.json"
```

Assign policy 2:

```powershell
az policy assignment create --name "swa-free-plan-only" --display-name "Static Web Apps: Free plan only" --policy "swa-free-plan-only" --scope $scope
```

A new assignment can take a few minutes until it is enforced.

The same steps work in the Azure portal under Policy, Definitions and Policy, Assignments.

## Step 2: Create your own repository

1. Click **Use this template** at the top of this page and create your own repository. It can be private.
2. Replace `site/index.html` with your website.

Only the folder `site` is published. Everything outside it stays in the repository.

## Step 3: Create the Static Web App

Create a resource of type **Static Web App** in the [Azure portal](https://portal.azure.com).

1. Select the subscription and create a resource group.
2. **Plan type: Free.** Standard is preselected. If you leave it, the policy denies the request at **Review + create**.
3. Pick any region. Azure serves static pages worldwide. If Azure rejects a region, choose another one.
4. Source: **GitHub**. Sign in and select your repository and the branch.
5. Build Presets: **Custom**. App location: `./site`. Leave Api location and Output location empty.

On creation, Azure commits a workflow file to `.github/workflows` in your repository and stores the deployment token as a secret. From then on, every push to the selected branch publishes the website.

Afterwards, bring the new workflow file into your local copy with `git pull`.

## Optional: test that the guard works

The website does not need this step. It only shows you that the guard is active.

In the portal, try to create a second Static Web App on the **Standard** plan. Azure must deny the request at **Review + create** and name the policy Static Web Apps: Free plan only. Nothing is created and nothing is billed.

## Limits

- **Free plan:** 100 GB of traffic per month and 250 MB per website, with no guaranteed availability. When a limit is reached, the site goes offline. There is no bill for it. Details are at [Microsoft](https://learn.microsoft.com/en-us/azure/static-web-apps/plans).
- **The guard has gaps.** It checks resources that are created or changed. It does not cover paid settings that apply to the whole subscription. One example is tested: a paid Defender for Cloud plan is not denied.
- **So also set up a budget with an alert,** for example at 1 CHF. The guide is at [Microsoft](https://learn.microsoft.com/en-us/azure/cost-management-billing/costs/tutorial-acm-create-budgets). A budget only reports costs, it does not stop anything.
- **Custom domain:** You can connect one on the Free plan at no cost, but you rent the name itself from a registrar. Set the DNS record there. The guard denies a DNS zone in Azure.
- **Static pages only.** Everything beyond that is a separate service with its own price. The guard denies it.

## Remove the guard

First set `$scope` as in step 1. Then:

```powershell
az policy assignment delete --name "allow-only-static-web-apps" --scope $scope
```

```powershell
az policy assignment delete --name "swa-free-plan-only" --scope $scope
```

```powershell
az policy definition delete --name "swa-free-plan-only"
```

## No warranty

The template describes my own setup as of November 2026. Microsoft can change prices, plans and limits at any time. Check your costs yourself in the Azure portal under Cost Management. I accept no liability for costs that arise on your account.

## License

[MIT](LICENSE)
