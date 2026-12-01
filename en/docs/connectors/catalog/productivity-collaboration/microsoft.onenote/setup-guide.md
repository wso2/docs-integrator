---
connector: true
connector_name: "microsoft.onenote"
title: "Setup Guide"
description: "How to set up and configure the ballerinax/microsoft.onenote connector."
---

import ThemedImage from '@theme/ThemedImage';
import useBaseUrl from '@docusaurus/useBaseUrl';

# Setup Guide

To use the Microsoft OneNote connector, you need a Microsoft 365 or Outlook.com account and an application registered in Microsoft Entra ID.

:::note
The screenshots in this guide are for illustration only. The Microsoft Entra admin center changes over time, so treat them as a visual reference rather than an exact match; follow the described actions and choose the values (application name, redirect URI, permissions, and so on) that fit your own scenario.
:::

## Prerequisites

- A Microsoft 365 or Outlook.com account and an application registered in Microsoft Entra ID

## Step 1: Register an application in Microsoft Entra ID

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com).
2. Navigate to **Entra ID**, then **App registrations** and click **New registration**.

   <ThemedImage
       alt="App registrations"
       sources={{
           light: useBaseUrl('/img/connectors/catalog/productivity-collaboration/microsoft.onenote/setup/setup-guide-1.jpg'),
           dark: useBaseUrl('/img/connectors/catalog/productivity-collaboration/microsoft.onenote/setup/setup-guide-1.jpg'),
       }}
   />

3. Enter a name of your choice and select the supported account types: accounts in your organization only, or accounts in any organization and personal Microsoft accounts if Outlook.com users must be able to sign in. Under **Redirect URI**, select the **Web** platform and enter the URI that receives the authorization code (a Microsoft-hosted page such as `https://jwt.ms` is a convenient choice for Step 4). The **Web** platform is required because the connector redeems the code using a client secret (a confidential-client flow); the public "Mobile and desktop applications" platform does not accept a client secret. Click **Register**.

   <ThemedImage
       alt="Register an application"
       sources={{
           light: useBaseUrl('/img/connectors/catalog/productivity-collaboration/microsoft.onenote/setup/setup-guide-2.jpg'),
           dark: useBaseUrl('/img/connectors/catalog/productivity-collaboration/microsoft.onenote/setup/setup-guide-2.jpg'),
       }}
   />

4. On the app's **Overview** page, note the **Application (client) ID** and **Directory (tenant) ID**.

   <ThemedImage
       alt="Overview of application"
       sources={{
           light: useBaseUrl('/img/connectors/catalog/productivity-collaboration/microsoft.onenote/setup/setup-guide-3.png'),
           dark: useBaseUrl('/img/connectors/catalog/productivity-collaboration/microsoft.onenote/setup/setup-guide-3.png'),
       }}
   />

## Step 2: Add Microsoft Graph permissions

1. In the registered application, go to **API permissions**, then **Add a permission**, then **Microsoft Graph**.

   <ThemedImage
       alt="Select Microsoft Graph"
       sources={{
           light: useBaseUrl('/img/connectors/catalog/productivity-collaboration/microsoft.onenote/setup/setup-guide-4.png'),
           dark: useBaseUrl('/img/connectors/catalog/productivity-collaboration/microsoft.onenote/setup/setup-guide-4.png'),
       }}
   />

2. Choose **Delegated permissions** and add the following permissions, then click **Add permissions**:

   - `Notes.ReadWrite` to read and write the signed-in user's notebooks
   - `Notes.Create` to create notebooks, sections and pages in the signed-in user's account
   - `Notes.ReadWrite.All` to read and write notebooks that other users have shared with the signed-in user (needed for the operations under `users/{userId}`)
   - `offline_access` so that the token response includes a refresh token

   <ThemedImage
       alt="Request API permissions"
       sources={{
           light: useBaseUrl('/img/connectors/catalog/productivity-collaboration/microsoft.onenote/setup/setup-guide-5.jpg'),
           dark: useBaseUrl('/img/connectors/catalog/productivity-collaboration/microsoft.onenote/setup/setup-guide-5.jpg'),
       }}
   />

3. If your organization requires administrator consent, click **Grant admin consent for `<your tenant>`** on the **API permissions** page and confirm **Yes**.

   <ThemedImage
       alt="Grant admin consent"
       sources={{
           light: useBaseUrl('/img/connectors/catalog/productivity-collaboration/microsoft.onenote/setup/setup-guide-6.png'),
           dark: useBaseUrl('/img/connectors/catalog/productivity-collaboration/microsoft.onenote/setup/setup-guide-6.png'),
       }}
   />

4. Confirm the permissions are listed under **Configured permissions**, with **Granted for `<your tenant>`** in the **Status** column if you granted admin consent.

   <ThemedImage
       alt="Configured permissions"
       sources={{
           light: useBaseUrl('/img/connectors/catalog/productivity-collaboration/microsoft.onenote/setup/setup-guide-7.png'),
           dark: useBaseUrl('/img/connectors/catalog/productivity-collaboration/microsoft.onenote/setup/setup-guide-7.png'),
       }}
   />

## Step 3: Create a client secret

1. Go to **Certificates & secrets**, then **New client secret**, add a description and an expiry, and click **Add**.

   <ThemedImage
       alt="Add a client secret"
       sources={{
           light: useBaseUrl('/img/connectors/catalog/productivity-collaboration/microsoft.onenote/setup/setup-guide-8.jpg'),
           dark: useBaseUrl('/img/connectors/catalog/productivity-collaboration/microsoft.onenote/setup/setup-guide-8.jpg'),
       }}
   />

2. Copy the secret **Value** immediately, it is shown only once. (The **Secret ID** shown next to it is just a label for the secret, not a credential.)

   <ThemedImage
       alt="Certificates & secrets"
       sources={{
           light: useBaseUrl('/img/connectors/catalog/productivity-collaboration/microsoft.onenote/setup/setup-guide-9.png'),
           dark: useBaseUrl('/img/connectors/catalog/productivity-collaboration/microsoft.onenote/setup/setup-guide-9.png'),
       }}
   />

## Step 4: Obtain a refresh token

OneNote in Microsoft Graph does not support application-only access, so every operation runs on behalf of a signed-in user and the connector authenticates with a refresh token.

1. Note the Microsoft Entra v2.0 endpoints for the app registered above:

   - Authorize: `https://login.microsoftonline.com/<TENANT>/oauth2/v2.0/authorize`
   - Token: `https://login.microsoftonline.com/<TENANT>/oauth2/v2.0/token`

2. Replace `<TENANT>` with your **Directory (tenant) ID** if the application accepts accounts in your organization only, or with `common` if it also accepts other organizations and personal Microsoft accounts. Replace `<CLIENT_ID>` with the value from Step 1.
3. Get an authorization code. This is an interactive sign-in and consent step, so paste this URL into a browser and sign in with the account whose notebooks the connector will use:

   ```text
   https://login.microsoftonline.com/<TENANT>/oauth2/v2.0/authorize?client_id=<CLIENT_ID>&response_type=code&redirect_uri=https%3A%2F%2Fjwt.ms&response_mode=query&scope=Notes.ReadWrite%20Notes.Create%20Notes.ReadWrite.All%20offline_access&state=12345
   ```

4. Accept the consent prompt. You land on `https://jwt.ms/?code=<AUTH_CODE>&state=12345`; copy the `code` value from that URL. It is single-use and short-lived, so use it in the next step within a few minutes.
5. Read the client secret into an environment variable without echoing it, so that it does not appear in the command or the shell history.

   - macOS / Linux (bash, zsh):

     ```bash
     read -rs CLIENT_SECRET && export CLIENT_SECRET
     ```

   - Windows (PowerShell):

     ```powershell
     $env:CLIENT_SECRET = [System.Net.NetworkCredential]::new('', (Read-Host -AsSecureString)).Password
     ```

6. Exchange the code for a refresh token by calling the token endpoint.

   - macOS / Linux (bash, zsh):

     ```bash
     curl -X POST "https://login.microsoftonline.com/<TENANT>/oauth2/v2.0/token" \
       --data-urlencode "client_id=<CLIENT_ID>" \
       --data-urlencode "client_secret=${CLIENT_SECRET}" \
       --data-urlencode "scope=Notes.ReadWrite Notes.Create Notes.ReadWrite.All offline_access" \
       --data-urlencode "code=<AUTH_CODE>" \
       --data-urlencode "redirect_uri=https://jwt.ms" \
       --data-urlencode "grant_type=authorization_code"
     ```

   - Windows (PowerShell): call `curl.exe` explicitly, because plain `curl` is aliased to `Invoke-WebRequest` and takes different flags.

     ```powershell
     curl.exe -X POST "https://login.microsoftonline.com/<TENANT>/oauth2/v2.0/token" `
       --data-urlencode "client_id=<CLIENT_ID>" `
       --data-urlencode "client_secret=$env:CLIENT_SECRET" `
       --data-urlencode "scope=Notes.ReadWrite Notes.Create Notes.ReadWrite.All offline_access" `
       --data-urlencode "code=<AUTH_CODE>" `
       --data-urlencode "redirect_uri=https://jwt.ms" `
       --data-urlencode "grant_type=authorization_code"
     ```

7. The JSON response includes a `refresh_token` field. Store it securely and use it as `refreshToken` in `Config.toml`, with the token endpoint above as `refreshUrl`.

:::note
The `access_token` in the same response is short-lived (about 1 hour) and is not used directly; the connector uses `refreshToken` to obtain new access tokens automatically.
:::

## Next steps

- [Action Reference](action-reference.md): Available operations
- [Example](example.md): Build an integration with the connector
