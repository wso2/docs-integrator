---
connector: true
connector_name: "microsoft.onenote"
title: "Setup Guide"
description: "How to set up and configure the ballerinax/microsoft.onenote connector."
---

# Setup Guide

To use the Microsoft OneNote connector, you need a Microsoft 365 or Outlook.com account and an application registered in Microsoft Entra ID.

:::note
The screenshots in this guide are for illustration only. The Microsoft Entra admin center changes over time, so treat them as a visual reference rather than an exact match — follow the described actions and choose the values (application name, redirect URI, permissions, and so on) that fit your own scenario.
:::

## Prerequisites

- A Microsoft 365 or Outlook.com account with access to OneNote notebooks
- Access to the [Microsoft Entra admin center](https://entra.microsoft.com)

## Register an Application in Microsoft Entra ID

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com).
2. Navigate to **Entra ID** > **App registrations** and click **New registration**.

   ![App registrations](/img/connectors/catalog/productivity-collaboration/microsoft.onenote/setup-guide-1.jpg)

3. Enter a name of your choice and select the supported account types: accounts in your organization only, or accounts in any organization and personal Microsoft accounts if Outlook.com users must be able to sign in. Under **Redirect URI**, select the **Web** platform and enter the URI that receives the authorization code (a Microsoft-hosted page such as `https://jwt.ms` is a convenient choice for the token exchange step). The **Web** platform is required because the connector uses a client secret (a confidential-client flow). Click **Register**.

   ![Register an application](/img/connectors/catalog/productivity-collaboration/microsoft.onenote/setup-guide-2.jpg)

4. On the app's **Overview** page, note the **Application (client) ID** and **Directory (tenant) ID**.

   ![Overview of application](/img/connectors/catalog/productivity-collaboration/microsoft.onenote/setup-guide-3.png)

## Add Microsoft Graph Permissions

1. In the registered application, go to **API permissions** > **Add a permission** > **Microsoft Graph**.

   ![Select Microsoft Graph](/img/connectors/catalog/productivity-collaboration/microsoft.onenote/setup-guide-4.png)

2. Choose **Delegated permissions** and add the following permissions, then click **Add permissions**:
   - `Notes.ReadWrite` — read and write the signed-in user's notebooks
   - `Notes.Create` — create notebooks, sections, and pages in the signed-in user's account
   - `Notes.ReadWrite.All` — read and write notebooks that other users have shared with the signed-in user (required for operations under `users/{userId}`)
   - `offline_access` — includes a refresh token in the token response

   ![Request API permissions](/img/connectors/catalog/productivity-collaboration/microsoft.onenote/setup-guide-5.jpg)

3. If your organization requires administrator consent, click **Grant admin consent for \<your tenant\>** on the **API permissions** page and confirm **Yes**.

   ![Grant admin consent](/img/connectors/catalog/productivity-collaboration/microsoft.onenote/setup-guide-6.png)

4. Confirm the permissions are listed under **Configured permissions**, with **Granted for \<your tenant\>** in the **Status** column if you granted admin consent.

   ![Configured permissions](/img/connectors/catalog/productivity-collaboration/microsoft.onenote/setup-guide-7.png)

## Create a Client Secret

1. Go to **Certificates & secrets** > **New client secret**, add a description and an expiry, and click **Add**.

   ![Add a client secret](/img/connectors/catalog/productivity-collaboration/microsoft.onenote/setup-guide-8.jpg)

2. Copy the secret **Value** immediately — it is shown only once. The **Secret ID** shown next to it is just a label for the secret, not a credential.

   ![Certificates & secrets](/img/connectors/catalog/productivity-collaboration/microsoft.onenote/setup-guide-9.png)

## Obtain a Refresh Token

OneNote in Microsoft Graph does not support application-only access, so every operation runs on behalf of a signed-in user and the connector authenticates with a refresh token.

Microsoft Entra's v2.0 endpoints for the app registered above:

- Authorize: `https://login.microsoftonline.com/<TENANT>/oauth2/v2.0/authorize`
- Token: `https://login.microsoftonline.com/<TENANT>/oauth2/v2.0/token`

Replace `<TENANT>` with your **Directory (tenant) ID** if the application accepts accounts in your organization only, or with `common` if it also accepts other organizations and personal Microsoft accounts.

**1. Get an authorization code.** Paste the following URL into a browser and sign in with the account whose notebooks the connector will use:

```text
https://login.microsoftonline.com/<TENANT>/oauth2/v2.0/authorize?client_id=<CLIENT_ID>&response_type=code&redirect_uri=https%3A%2F%2Fjwt.ms&response_mode=query&scope=Notes.ReadWrite%20Notes.Create%20Notes.ReadWrite.All%20offline_access&state=12345
```

Accept the consent prompt. You will land on `https://jwt.ms/?code=<AUTH_CODE>&state=12345` — copy the `code` value from the URL. It is single-use and short-lived, so use it within a few minutes.

**2. Exchange the code for a refresh token.**

macOS / Linux (bash, zsh):

```bash
read -rs CLIENT_SECRET && export CLIENT_SECRET
```

```bash
curl -X POST "https://login.microsoftonline.com/<TENANT>/oauth2/v2.0/token" \
  --data-urlencode "client_id=<CLIENT_ID>" \
  --data-urlencode "client_secret=${CLIENT_SECRET}" \
  --data-urlencode "scope=Notes.ReadWrite Notes.Create Notes.ReadWrite.All offline_access" \
  --data-urlencode "code=<AUTH_CODE>" \
  --data-urlencode "redirect_uri=https://jwt.ms" \
  --data-urlencode "grant_type=authorization_code"
```

Windows (PowerShell):

```powershell
$env:CLIENT_SECRET = [System.Net.NetworkCredential]::new('', (Read-Host -AsSecureString)).Password
```

```powershell
curl.exe -X POST "https://login.microsoftonline.com/<TENANT>/oauth2/v2.0/token" `
  --data-urlencode "client_id=<CLIENT_ID>" `
  --data-urlencode "client_secret=$env:CLIENT_SECRET" `
  --data-urlencode "scope=Notes.ReadWrite Notes.Create Notes.ReadWrite.All offline_access" `
  --data-urlencode "code=<AUTH_CODE>" `
  --data-urlencode "redirect_uri=https://jwt.ms" `
  --data-urlencode "grant_type=authorization_code"
```

The JSON response includes a `refresh_token` field — store it securely and use it as `refreshToken` when configuring the connector, together with the token endpoint URL as `refreshUrl`.

:::note
The `access_token` in the same response is short-lived (~1 hour) and is not used directly; the connector uses `refreshToken` to obtain new access tokens automatically.
:::

## Next steps

- [Action Reference](action-reference.md) - Available operations