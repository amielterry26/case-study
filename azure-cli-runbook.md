# Azure Account & Credentials Runbook (Solo Account)

Purpose  
This document defines how Azure access is created, verified, and maintained.
It is intentionally minimal to avoid IAM sprawl and credential confusion.

---

## 1. Identity Model (Simple & Intentional)

### Azure Tenant
- Azure access is scoped to a **tenant** (directory)
- All users, apps, and permissions live inside the tenant
- You typically have one tenant per personal or business setup

---

### Primary User (Daily Admin)

- Your personal Microsoft account or Azure AD user
- Used for:
    - Azure Portal
    - CLI access
    - Resource creation
    - Billing visibility

Permissions:
- Owner or Contributor at the subscription level

Rules:
- Used for daily work
- MFA enabled
- No shared credentials

---

### Emergency / Recovery Access

- Same Microsoft account recovery mechanisms
- Backup MFA methods enabled
- Tenant recovery via Microsoft account

No separate “root” user exists like AWS.

---

## 2. Post-Setup Verification Checklist

### Portal Access

- Sign in to https://portal.azure.com
- Confirm you can see:
    - Subscriptions
    - Resource Groups
    - Billing

If the portal loads correctly, interactive access is healthy.

---

### CLI Access Verification

Run locally:

    az account show

Expected:
- Subscription ID shown
- Tenant ID shown
- No authentication errors

If this fails, CLI authentication must be re-established.

---

## 3. Azure CLI Installation (macOS)

Install:

    brew install azure-cli

Verify:

    az version

---

## 4. Authenticate Azure CLI (Interactive)

Sign in:

    az login

This opens a browser window.
Authenticate using your Microsoft account.

After login, verify:

    az account list

Set default subscription if needed:

    az account set --subscription "<SUBSCRIPTION_ID>"

---

## 5. Service Principals (Only If Needed)

Service principals are Azure’s equivalent of machine users.

Use **only if**:
- CI/CD requires non-interactive access
- GitHub Actions or automation is involved

Create service principal:

    az ad sp create-for-rbac \
      --name "automation-sp" \
      --role Contributor \
      --scopes /subscriptions/<SUBSCRIPTION_ID>

Save output:
- appId
- password
- tenant

Treat these like AWS access keys.

---

## 6. Verify Permissions

Run:

    az group list

Expected:
- Resource groups listed
- No permission errors

If access is denied, check role assignment at subscription or resource group scope.

