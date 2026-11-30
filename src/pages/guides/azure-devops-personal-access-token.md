---
layout: ../../layouts/Page.astro
title: Create an Azure DevOps personal access token
description: How to create a short-lived Azure DevOps personal access token with only the access you need, and how to store and revoke it.
intro: A quick reference for creating a personal access token (PAT) in Azure DevOps.
---

A personal access token (PAT) lets a tool on your PC sign in to Azure DevOps as you, without your password. Give it only the access the task needs, and the shortest expiry that still works.

## Create the token

1. Sign in to Azure DevOps.
2. Select **User settings** (the person-and-gear icon in the top-right corner), then **Personal access tokens**.

![Azure DevOps top bar with the User settings icon selected and Personal access tokens highlighted in the menu](/images/guides/azure-devops-pat-user-settings.png)

3. Select **New Token**.
4. Fill in the panel:
   - **Name:** something that says what it's for, such as `Push F&O build packages`.
   - **Organization:** the organization the token is for.
   - **Expiration:** as short as practical. For a one-off task, a few days is enough.
   - **Scopes:** select **Custom defined**, then tick only what the task needs. Select **Show all scopes** if the one you need isn't listed.
5. Select **Create**.
6. Copy the token right away. Azure DevOps shows it only once.

## Which scope to choose

| Task | Scope |
|---|---|
| Push packages to an Azure Artifacts feed | **Packaging: Read & write** |
| Register a self-hosted build agent | **Agent Pools: Read & manage** |

## Keep it safe

- **Don't paste it** into documents, chats, scripts, or source control. Paste it only when a tool prompts for it.
- **Treat it like a password.** Anyone with the token can act as you, within its scope.
- **Revoke it when you're done.** Go back to **Personal access tokens**, select the token, and select **Revoke**. A revoked token stops working immediately.
