# Azure Cost Visibility Dashboard

![Azure](https://img.shields.io/badge/Cloud-Microsoft%20Azure-0078D4?logo=microsoftazure&logoColor=white)
![Terraform](https://img.shields.io/badge/IaC-Terraform-7B42BC?logo=terraform&logoColor=white)
![Cost Management](https://img.shields.io/badge/Cost%20Management-Budgets-0078D4)
![Logic Apps](https://img.shields.io/badge/Automation-Logic%20Apps-0078D4)
![Difficulty](https://img.shields.io/badge/Difficulty-Beginner-brightgreen)
![Time](https://img.shields.io/badge/Time-3%E2%80%934%20hours-lightgrey)


## [🎬 Watch Me Build This Lab!](https://streamable.com/rhmcoo)


## Table of Contents

1. [Overview](#1-overview)
2. [Architecture](#2-architecture)
3. [What This Project Does and Does Not Do](#3-what-this-project-does-and-does-not-do)
4. [Prerequisites](#4-prerequisites)
5. [Project Variables](#5-project-variables)
6. [Step-by-Step Instructions](#6-step-by-step-instructions)
7. [Validation](#7-validation)
8. [Security Considerations](#8-security-considerations)
9. [Troubleshooting](#9-troubleshooting)
10. [Teardown](#10-teardown)
11. [Extending the Project](#11-extending-the-project)
12. [Key Takeaways](#12-key-takeaways)

---

## 1. Overview

### The business problem

Many small businesses move to the cloud expecting lower costs, then receive bills full of line items like `Microsoft.Compute/virtualMachines: $340` that nobody can interpret, predict, or explain. Surprise bills are rarely malicious. They come from a forgotten resource, a wrong VM size, or a workload nobody was watching.

### The solution

This project builds the foundation of a cost awareness system on Azure:

- A **monthly budget** on the subscription with **alerts at $50, $100, and $200** (25%, 50%, and 100% of a $200 limit)
- An **action group** that emails the owner when a threshold is crossed
- A **Logic App** that receives the same alert through a webhook and sends a formatted email
- A **Log Analytics workspace** that collects the subscription's activity log (who created or changed what)
- An **Azure Workbook** as a starting point for a dashboard

Everything except the Logic App's steps and the Workbook is deployed with **Terraform**.

**Services used:** Azure Cost Management (budgets), Azure Monitor (action groups, diagnostic settings, Workbooks), Log Analytics, Logic Apps, Terraform

---

## 2. Architecture

### 2.1 Components and Data Flow

```mermaid
flowchart LR
    OWNER["Business owner<br/>(email inbox)"]
    O365["Office 365 Outlook<br/>connector"]

    subgraph SUB["Azure Subscription"]
        CM["Cost Management budget<br/>budget-cost-yourname<br/>200 USD per month<br/>Alerts: 25%, 50%, 100% actual"]
        ACT["Subscription Activity Log<br/>Administrative, Security, Policy"]
        DIAG["Diagnostic setting<br/>diag-sub-to-law"]
        ARG["Azure Resource Graph<br/>(resource inventory)"]

        subgraph RG["Resource Group: rg-cost-dashboard-yourname (East US)"]
            AG["Action group<br/>ag-cost-alerts-yourname<br/>Email receiver + Logic App webhook"]
            LA["Logic App<br/>la-cost-alert-yourname<br/>HTTP trigger > Send email (V2)"]
            LAW[("Log Analytics workspace<br/>law-cost-yourname")]
            WB["Azure Workbook<br/>Cost Visibility Dashboard"]
        end
    end

    CM -- "threshold crossed" --> AG
    AG -- "1. direct email" --> OWNER
    AG -- "2. webhook POST" --> LA
    LA --> O365
    O365 --> OWNER
    ACT --> DIAG
    DIAG --> LAW
    ARG --> WB
    LAW -. "available for queries" .-> WB
```

### 2.2 Alert Flow

```mermaid
sequenceDiagram
    participant CM as Cost Management (budget)
    participant AG as Action group
    participant Mail as Owner inbox
    participant LA as Logic App
    participant O365 as Office 365 connector

    CM->>CM: Compare actual spend to the 200 USD budget
    CM->>AG: Threshold crossed (25, 50 or 100 percent)
    AG->>Mail: Direct alert email
    AG->>LA: Webhook POST to the HTTP trigger URL
    LA->>O365: Send an email (V2) with the alert body
    O365->>Mail: Formatted alert email
    Note over CM,AG: Cost data is not real time, so alerts can lag
```

### 2.3 What Terraform Builds vs. What Is Configured by Hand

| Component | How it is created |
|-----------|-------------------|
| Resource group, Log Analytics workspace, action group (email receiver), subscription budget with 3 alert thresholds, Logic App container, activity log diagnostic setting | **Terraform** (6 resources) |
| Logic App trigger and "Send email" step, Office 365 connection | **Portal** (visual designer) |
| Logic App added as an action group receiver | **Azure CLI** (needs the trigger URL, which only exists after the designer step) |
| Workbook | **Portal** |

---

## 3. What This Project Does and Does Not Do

Being precise about scope matters in cost management, so here it is plainly.

| It does | It does not (yet) |
|---------|-------------------|
| Watch actual subscription spend against a $200 monthly budget | Stop, pause, or delete any resource when a threshold is crossed |
| Email the owner at $50, $100, and $200 | Alert on **forecasted** spend (only actual spend is configured) |
| Send a second, formatted email through a Logic App | Break spend down by service, resource group, or week on its own |
| Collect the subscription activity log into Log Analytics | Load cost data into Log Analytics |
| Provide a saved Workbook starting point | Generate an automatic weekly comparison report |

> The Workbook built in this lab runs a **Resource Graph query that lists resource groups and their locations**. That is an inventory view, not a spend view. Section [11](#11-extending-the-project) covers how to turn it into a true cost dashboard.

> **Budgets are smoke detectors, not sprinklers.** A budget notifies. It never stops spending.

---

## 4. Prerequisites

- [ ] Azure subscription, with rights to create a budget (Owner, or Cost Management Contributor) and to create diagnostic settings on the subscription
- [ ] Terraform and the Azure CLI installed (see below)
- [ ] A **work or school (Microsoft 365) mailbox** for the Office 365 Outlook connector. Personal Outlook.com accounts use a different connector.
- [ ] An email address to receive alerts

**macOS**

```bash
brew tap hashicorp/tap && brew install hashicorp/tap/terraform
terraform --version
brew install azure-cli
az --version
az login
az account set --subscription "Azure subscription 1"
az account show
```

**Windows (PowerShell)**

```powershell
# Terraform: download from https://developer.hashicorp.com/terraform/install,
# extract to C:\terraform\, then:
[Environment]::SetEnvironmentVariable("PATH", $env:PATH + ";C:\terraform", "User")
terraform --version

# Azure CLI: https://aka.ms/installazurecliwindows
az --version
az login
az account set --subscription "Azure subscription 1"
az account show
```

### Folder setup

```bash
mkdir ~/cost-dashboard-001 && cd ~/cost-dashboard-001
touch main.tf variables.tf outputs.tf terraform.tfvars
```

```powershell
New-Item -ItemType Directory -Path "$HOME\cost-dashboard-001"
cd "$HOME\cost-dashboard-001"
New-Item -ItemType File main.tf, variables.tf, outputs.tf, terraform.tfvars
```

### Repository hygiene

`terraform.tfvars` contains your email address, and Terraform state can contain sensitive values. Keep both out of Git. This repo includes a `.gitignore` and a `terraform.tfvars.example` with placeholders.

---

## 5. Project Variables

| Item | Value |
|------|-------|
| Resource group | `rg-cost-dashboard-[yourname]` |
| Region | `East US` |
| Log Analytics workspace | `law-cost-[yourname]` (PerGB2018, 30-day retention) |
| Action group | `ag-cost-alerts-[yourname]` (short name `costalerts`) |
| Budget | `budget-cost-[yourname]`, $200 per month, subscription scope |
| Alert thresholds | 25% ($50), 50% ($100), 100% ($200), all **Actual**, operator `GreaterThan` |
| Logic App | `la-cost-alert-[yourname]` |
| Diagnostic setting | `diag-sub-to-law` (Administrative, Security, Policy) |
| Workbook | `Cost Visibility Dashboard` |

---

## 6. Step-by-Step Instructions

### Step 1: Define the variables

`variables.tf` declares `yourname`, `location` (default `East US`), `alert_email`, `tags`, plus `budget_amount` (default 200) and `budget_start_date`.

### Step 2: Set your values

Copy `terraform.tfvars.example` to `terraform.tfvars` and edit it:

```hcl
yourname          = "yourname"
location          = "East US"
alert_email       = "you@example.com"
budget_start_date = "2026-12-01T00:00:00Z"   # first day of the current (or a future) month
```

> **The budget start date must be the first day of the current or a future month** (RFC 3339). A stale date causes `BudgetStartDateInvalid`.

### Step 3: Review `main.tf`

| Resource | Why it exists |
|----------|---------------|
| `azurerm_resource_group` | Container for the project; deleting it cleans up the resources inside |
| `azurerm_log_analytics_workspace` | Central store for logs and queries. PerGB2018 means pay per GB ingested |
| `azurerm_monitor_action_group` | Reusable "who gets notified" list. Email receiver with the common alert schema |
| `azurerm_consumption_budget_subscription` | Watches subscription spend. Three notifications, each pointing at the action group through `contact_groups` |
| `azurerm_logic_app_workflow` | The Logic App container. The workflow steps are built in the portal |
| `azurerm_monitor_diagnostic_setting` | Sends the subscription activity log to Log Analytics |

Notes on the design:

- `data.azurerm_client_config` reads your `az login` session to get the subscription ID.
- The action group ignores changes to `logic_app_receiver`, because that receiver is added by the CLI in Step 6. Without this, a later `terraform apply` would remove it.
- A **GreaterThan 25%** notification fires when spend passes $50, not when it equals $50.

### Step 4: Review `outputs.tf`

Outputs print the resource group name, workspace ID, Logic App name and ID, and action group name and ID. They save you from hunting through the portal.

> The Logic App's **trigger URL** is not a Terraform output. It only exists after you add the HTTP trigger in the designer, and the Logic App's `access_endpoint` attribute is a different value.

### Step 5: Deploy

```bash
terraform init
terraform plan
terraform apply
```

**Expected result:** `Plan: 6 to add`, then `Apply complete! Resources: 6 added`. Deployment takes about 2 to 3 minutes.

### Step 6: Configure the Logic App

#### 6A. Build the workflow in the designer

1. In the portal, open `rg-cost-dashboard-[yourname]` and select `la-cost-alert-[yourname]`.
2. Open the **Logic app designer**.
3. **Add a trigger:** search for **HTTP** and choose **When a HTTP request is received**.
4. Save, then **copy the HTTP POST URL**. This is the webhook Azure Monitor will call.
5. **+ New step:** search **Office 365 Outlook** and choose **Send an email (V2)**. Sign in when prompted.
6. Fill in the email:
   - **To:** your alert email address
   - **Subject:** `Azure Cost Alert: Budget Threshold Reached`
   - **Body:** add the **Body** dynamic content from the HTTP trigger
7. Click **Save**.

> **Treat the trigger URL as a secret.** It contains a signature, and anyone who has it can trigger the workflow.

#### 6B. Attach the Logic App to the action group

```bash
SUB_ID=$(az account show --query id -o tsv)

az monitor action-group update \
  --name ag-cost-alerts-[yourname] \
  --resource-group rg-cost-dashboard-[yourname] \
  --add-action logicapp la-webhook \
    "/subscriptions/$SUB_ID/resourceGroups/rg-cost-dashboard-[yourname]/providers/Microsoft.Logic/workflows/la-cost-alert-[yourname]" \
    "<LOGIC_APP_TRIGGER_URL>"
```

```powershell
$subId = az account show --query id -o tsv

az monitor action-group update `
  --name ag-cost-alerts-[yourname] `
  --resource-group rg-cost-dashboard-[yourname] `
  --add-action logicapp la-webhook `
    "/subscriptions/$subId/resourceGroups/rg-cost-dashboard-[yourname]/providers/Microsoft.Logic/workflows/la-cost-alert-[yourname]" `
    "<LOGIC_APP_TRIGGER_URL>"
```

Keep the URL in quotes: it contains `&` characters. If the syntax differs in your CLI version, check `az monitor action-group update --help`.

**Expected result:** the action group now lists both an email receiver and a Logic App receiver.

### Step 7: Build the Workbook

1. In the portal, open **Monitor > Workbooks**, then **+ New**.
2. **+ Add > Add query**, data source **Azure Resource Graph**, and run:

   ```kusto
   resourcecontainers
   | where type == "microsoft.resources/subscriptions/resourcegroups"
   | project resourceGroup, location
   ```

3. Click **Run Query**, then **Done Editing**.
4. *(Optional)* **+ Add > Add metric**, choose your subscription, and look for **Cost Management** as a resource type. Cost data is not exposed as standard Azure Monitor metrics, so if nothing is offered, skip this step.
5. **Save** as `Cost Visibility Dashboard`, choose `rg-cost-dashboard-[yourname]`, and click **Apply**.

**Expected result:** the Workbook appears under **Monitor > Workbooks** and the query returns your resource groups.

---

## 7. Validation

### Checklist

| Check | What to confirm |
|-------|-----------------|
| Resource group | `rg-cost-dashboard-[yourname]` exists |
| Budget | `budget-cost-[yourname]` appears under Cost Management > Budgets with three alert conditions |
| Action group | `ag-cost-alerts-[yourname]` exists with an email receiver and the Logic App receiver |
| Logic App | `la-cost-alert-[yourname]` is **Enabled**, with an HTTP trigger and a Send email action |
| Log Analytics | `law-cost-[yourname]` exists |
| Diagnostic setting | Activity log is being sent to the workspace |
| Workbook | Saved and visible under Monitor > Workbooks |

### Functional tests

A budget will not fire in a lab with little spend, so test the notification path directly.

1. **Action group test:** **Monitor > Alerts > Action groups > ag-cost-alerts-[yourname] > Test**. Choose a sample alert type and confirm you receive the email.
2. **Logic App test:** send a request straight to the trigger and confirm the email arrives:

   ```bash
   curl -X POST "<LOGIC_APP_TRIGGER_URL>" \
     -H "Content-Type: application/json" \
     -d '{"test": "budget alert test"}'
   ```

   Then open the Logic App's **Run history** and confirm a successful run.
3. **Activity log in Log Analytics** (allow a few minutes for data): open the workspace > **Logs** and run:

   ```kusto
   AzureActivity
   | where TimeGenerated > ago(7d)
   | where CategoryValue == "Administrative"
   | where tolower(OperationNameValue) endswith "/write"
   | summarize Operations = count() by Caller, ResourceGroup
   | order by Operations desc
   ```

   This shows who created or changed resources, which is the first question to ask when a cost spike appears.

> **Evidence hygiene:** never screenshot or commit the Logic App trigger URL.

### Evidence

Add screenshots to `docs/images/` and update the paths.

| Step | Screenshot |
|------|-----------|
| `terraform apply` (6 added) | `![Apply](docs/images/01-terraform-apply.png)` |
| Budget with three alert conditions | `![Budget](docs/images/02-budget.png)` |
| Action group with both receivers | `![Action group](docs/images/03-action-group.png)` |
| Logic App designer | `![Designer](docs/images/04-logic-app-designer.png)` |
| Test email received | `![Email](docs/images/05-test-email.png)` |
| Workbook | `![Workbook](docs/images/06-workbook.png)` |

---

## 8. Security Considerations

| Topic | What to know |
|-------|--------------|
| **The trigger URL is a credential** | The Logic App's HTTP trigger URL includes a signature. Anyone holding it can run the workflow. Do not commit it, screenshot it, or share it. Regenerate the access key if it leaks, and restrict inbound callers where your setup allows. |
| **Connector identity** | The Office 365 connection runs as the person who signed in. If that account is disabled or its password changes, the connection breaks. For real use, authenticate with a dedicated service or shared mailbox account. |
| **Cost signals are security signals** | A sudden spend spike can point to a misconfiguration, a forgotten resource, or a compromised account running unauthorized workloads. |
| **Alerts are not instant** | Cost data lags, so budget alerts can arrive hours late. Do not treat them as your only detection control. |
| **Notify, don't enforce** | Budgets do not stop spending. Pair them with automation (for example, an action group that triggers a runbook) and with Azure Policy guardrails. See [Lab 05](../lab05-governance-hardening/README.md). |
| **Actual-only thresholds** | This lab alerts on actual spend. Adding a **forecasted** threshold gives earlier warning. |
| **Least privilege** | Creating budgets needs write rights, but viewing costs needs only **Cost Management Reader**. Give most people the lower role. |
| **Protect the workspace** | The activity log records caller identities and resource names. Restrict who can query `law-cost-[yourname]`, and keep retention only as long as you need it. |
| **Secrets in the repo** | `terraform.tfvars` holds your email address. Keep it out of Git, and treat Terraform state as sensitive. |
| **Alert content** | Alert emails can include subscription IDs and spend amounts. Send them only to the intended recipients. |
| **Drift** | Adding the Logic App receiver through the CLI makes the action group differ from the Terraform code. The `ignore_changes` setting prevents Terraform from undoing it, but document the manual step. |

---

## 9. Troubleshooting

| Error | Cause | Resolution |
|-------|-------|------------|
| `BudgetStartDateInvalid` | Start date is not the first of the current or a future month | Set `budget_start_date` to the first day of the current month |
| `AuthorizationFailed` on the budget | Missing Cost Management rights | `az role assignment create --role "Cost Management Contributor" --assignee <your-email> --scope /subscriptions/<sub-id>` |
| Diagnostic setting creation fails | Missing rights at subscription scope | Confirm you have Owner, or Monitoring Contributor, on the subscription |
| Logic App email step asks you to sign in | Office 365 needs interactive authentication | Sign in through the designer. Terraform cannot automate this |
| Office 365 connector will not sign in with a personal account | It requires a work or school mailbox | Use a Microsoft 365 account, or switch to the Outlook.com connector |
| `az monitor action-group update` fails | Wrong argument count or unquoted URL | Use the form: `--add-action logicapp NAME RESOURCE_ID CALLBACK_URL`, and quote the URL |
| Alert email not received | Budget thresholds need real spend to be crossed | Use **Test** on the action group, or `curl` the Logic App trigger |
| Two emails arrive per alert | The action group emails directly, and the Logic App emails again | Expected. Remove the direct email receiver if you only want the Logic App message |
| Logic App run fails | Connector not authorized, or the body field is empty | Re-authorize the connection and check the run history for the failing step |
| Workbook query returns nothing | No access, or wrong scope | Confirm you can read the subscription and that the scope is set to it |
| `terraform apply` later removes the Logic App receiver | Drift from the manual CLI step | Keep `ignore_changes = [logic_app_receiver]` on the action group |
| `terraform destroy` fails: resource group contains other resources | The Office 365 connection created in the portal is not tracked by Terraform | Delete the API connection in the resource group, or run `az group delete --name rg-cost-dashboard-[yourname] --yes`, then re-run `terraform destroy` |

---

## 10. Teardown

```bash
terraform destroy
```

Type `yes` when prompted. This removes the resource group and everything in it, the **subscription budget**, and the **subscription diagnostic setting**.

If destroy stops because the resource group contains resources Terraform does not manage (such as the Office 365 API connection created in the designer), delete those first, or delete the resource group with the CLI and run `terraform destroy` again.

> In a real environment you would keep the budget. Destroying it removes your cost alerts.

---

## 11. Extending the Project

The pieces above are the plumbing. To make this match its name, turn the Workbook into a real spend dashboard:

| Goal | Approach |
|------|----------|
| **Spend by service, resource group, and week** | Use **Cost Management > Cost analysis** with grouped and filtered views, or build a Workbook that queries the Cost Management query API through the Azure Resource Manager data source |
| **Weekly comparison report** | Save a cost analysis view and schedule it to be emailed, or export cost data on a schedule to a storage account and report from there |
| **Forecast warnings** | Add `threshold_type = "Forecasted"` notifications at 100% |
| **Automated response** | Point the action group at a runbook or Function that tags or shuts down non-critical resources |
| **Per-team budgets** | Add budgets at resource group scope, or use tags for chargeback |
| **Cost attribution** | Enforce a required tag (for example `CostCenter`) with Azure Policy, then group cost analysis by tag |

---

## 12. Key Takeaways

- Lead with the outcome: business owners should know **before** the bill arrives that spend is trending up.
- Budgets notify, they do not enforce. Awareness only becomes control when it is paired with automation and policy.
- Terraform provisions the resources, but some pieces (the Logic App workflow, its connector sign-in, the action group receiver) need portal or CLI steps. Document them so the project is repeatable.
- A webhook URL is a secret. Handle it like a password.
- Be honest about scope. The pieces built here give alerting and a starting dashboard, and the extension table shows what separates that from full cost visibility.

---

## Repository Structure

```text
.
├── README.md
├── .gitignore
├── main.tf
├── variables.tf
├── outputs.tf
├── terraform.tfvars.example
└── docs/
    └── images/
```
