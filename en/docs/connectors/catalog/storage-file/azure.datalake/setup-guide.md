---
connector: true
connector_name: "azure.datalake"
title: "Setup Guide"
description: "How to set up and configure the ballerinax/azure.datalake connector."
---

import ThemedImage from '@theme/ThemedImage';
import useBaseUrl from '@docusaurus/useBaseUrl';

# Setup Guide

To use the Azure Data Lake connector, you need an Azure subscription, a storage account with a hierarchical namespace, and an application registered in Microsoft Entra ID. The connector calls the storage account on behalf of a signed-in user, so that user also needs a data-plane role on the account.

:::note
The screenshots in this guide are for illustration only. The Microsoft Entra admin center changes over time, so treat them as a visual reference rather than an exact match, follow the described actions and choose the values (application name, redirect URI, permissions, and so on) that fit your own scenario.
:::

## Prerequisites

- An Azure subscription with permission to create a storage account and register an application in Microsoft Entra ID.

## Step 1: Create a storage account with hierarchical namespace

1. Sign in to the [Azure portal](https://portal.azure.com/) with an account that has an active subscription.
2. Search for **Storage accounts** and select **Create**.
3. Choose a subscription, resource group, region and a globally unique account name.
4. On the **Advanced** tab, select **Enable hierarchical namespace**.
5. Create the account.
6. Note the account's Data Lake endpoint, `https://<storage-account-name>.dfs.core.windows.net`. The connector sends every request to this URL.

## Step 2: Grant data-plane access

1. Open the storage account's **Access control (IAM)** page and select **Add**, then **Add role assignment**.
2. Assign one of the following roles to the user account that will sign in during Step 6:

   | Role | Purpose |
   |---|---|
   | **Storage Blob Data Reader** | Read filesystems, directories and files, sufficient for read-only integrations |
   | **Storage Blob Data Contributor** | Read and write data |
   | **Storage Blob Data Owner** | Also change owners, permissions and access control lists |

   Management roles such as **Owner** or **Contributor** on the account don't grant access to its data. A new role assignment can take up to 30 minutes to take effect.

## Step 3: Register an application in Microsoft Entra ID

1. Sign in to the [Microsoft Entra admin center](https://entra.microsoft.com).
2. Navigate to **Entra ID**, then **App registrations** and click **New registration**.

   <ThemedImage
       alt="App registrations"
       sources={{
           light: useBaseUrl('/img/connectors/catalog/storage-file/azure.datalake/setup/setup-guide-1.jpg'),
           dark: useBaseUrl('/img/connectors/catalog/storage-file/azure.datalake/setup/setup-guide-1.jpg'),
       }}
   />

3. Enter a name of your choice and select the account types appropriate for your organization. Add a **Redirect URI** under the **Web** platform, this is where the sign-in flow returns the authorization code (a Microsoft-hosted page such as `https://jwt.ms` is a convenient choice for Step 6). The **Web** platform is required because the connector redeems the code using a client secret; the public "Mobile and desktop applications" platform does not accept one. Click **Register**.

   <ThemedImage
       alt="Register an application"
       sources={{
           light: useBaseUrl('/img/connectors/catalog/storage-file/azure.datalake/setup/setup-guide-2.jpeg'),
           dark: useBaseUrl('/img/connectors/catalog/storage-file/azure.datalake/setup/setup-guide-2.jpeg'),
       }}
   />

4. On the app's **Overview** page, note the **Application (client) ID** and the **Directory (tenant) ID**, you need both for `Config.toml`, and the tenant ID to build the token endpoint in Step 6.

   <ThemedImage
       alt="Overview of application"
       sources={{
           light: useBaseUrl('/img/connectors/catalog/storage-file/azure.datalake/setup/setup-guide-3.jpeg'),
           dark: useBaseUrl('/img/connectors/catalog/storage-file/azure.datalake/setup/setup-guide-3.jpeg'),
       }}
   />

## Step 4: Add the Azure Storage permission

1. In the registered application, go to **API permissions**, then **Add a permission** and select **Azure Storage** from the **Microsoft APIs** tab.
2. Choose **Delegated permissions**, select `user_impersonation` (access Azure Storage as the signed-in user), and click **Add permissions**.

   The permission lets the application take any action the signed-in user is allowed to, so what the connector can do is limited by the user's role from Step 2. The `offline_access` scope, which returns a refresh token, is requested at sign-in in Step 6 and doesn't need to be added here.

3. If your organization requires admin consent, click **Grant admin consent for your tenant** on the **API permissions** page and confirm **Yes**.

## Step 5: Create a client secret

1. Go to **Certificates & secrets**, then **New client secret**, add a description and an expiry, and click **Add**.

   <ThemedImage
       alt="Add a client secret"
       sources={{
           light: useBaseUrl('/img/connectors/catalog/storage-file/azure.datalake/setup/setup-guide-5.jpeg'),
           dark: useBaseUrl('/img/connectors/catalog/storage-file/azure.datalake/setup/setup-guide-5.jpeg'),
       }}
   />

2. Copy the secret **Value** immediately, it is shown only once. (The **Secret ID** next to it is just a label, not a credential.)

   <ThemedImage
       alt="Certificates & secrets"
       sources={{
           light: useBaseUrl('/img/connectors/catalog/storage-file/azure.datalake/setup/setup-guide-4.jpeg'),
           dark: useBaseUrl('/img/connectors/catalog/storage-file/azure.datalake/setup/setup-guide-4.jpeg'),
       }}
   />

## Step 6: Obtain a refresh token

Replace `<TENANT_ID>`, `<CLIENT_ID>` and `<CLIENT_SECRET>` in the commands below with the values from Steps 3 and 5. Use your directory (tenant) ID for a single-tenant application, or `common` for a multi-tenant one.

1. Get an authorization code. This is an interactive sign-in and consent step, so it cannot be done with curl. Paste this URL into a browser and sign in with the user account that has the role from Step 2:

   ```text
   https://login.microsoftonline.com/<TENANT_ID>/oauth2/v2.0/authorize?client_id=<CLIENT_ID>&response_type=code&redirect_uri=https%3A%2F%2Fjwt.ms&response_mode=query&scope=https%3A%2F%2Fstorage.azure.com%2Fuser_impersonation%20offline_access&state=12345
   ```

2. Accept the consent prompt. You land on `https://jwt.ms/?code=<AUTH_CODE>&state=12345`. Copy the `code` value from that URL. It is single-use and short-lived, so use it within a few minutes.
3. Exchange the code for a refresh token.

   - macOS or Linux:

     ```bash
     curl -X POST "https://login.microsoftonline.com/<TENANT_ID>/oauth2/v2.0/token" \
       --data-urlencode "client_id=<CLIENT_ID>" \
       --data-urlencode "client_secret=<CLIENT_SECRET>" \
       --data-urlencode "scope=https://storage.azure.com/user_impersonation offline_access" \
       --data-urlencode "code=<AUTH_CODE>" \
       --data-urlencode "redirect_uri=https://jwt.ms" \
       --data-urlencode "grant_type=authorization_code"
     ```

   - Windows PowerShell (call `curl.exe` explicitly, because plain `curl` is aliased to `Invoke-WebRequest` and takes different flags):

     ```powershell
     curl.exe -X POST "https://login.microsoftonline.com/<TENANT_ID>/oauth2/v2.0/token" `
       --data-urlencode "client_id=<CLIENT_ID>" `
       --data-urlencode "client_secret=<CLIENT_SECRET>" `
       --data-urlencode "scope=https://storage.azure.com/user_impersonation offline_access" `
       --data-urlencode "code=<AUTH_CODE>" `
       --data-urlencode "redirect_uri=https://jwt.ms" `
       --data-urlencode "grant_type=authorization_code"
     ```

4. Copy the `refresh_token` field from the JSON response. It is the `refreshToken` value for `Config.toml`. The connector refreshes against the same token endpoint you just called, `https://login.microsoftonline.com/<TENANT_ID>/oauth2/v2.0/token`.

:::note
The `access_token` in the same response is short-lived (about an hour) and is not used directly. The connector uses the refresh token to mint new access tokens automatically.
:::

## Next steps

- [Action Reference](action-reference.md): Available operations
- [Example](example.md): Build an integration with the connector
