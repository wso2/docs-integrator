---
connector: true
connector_name: "xero.assets"
title: "Setup Guide"
description: "How to set up and configure the ballerinax/xero.assets connector."
---

# Setup Guide

To use the Xero Assets connector you need a Xero account and an app registered with the Xero developer portal.

## Prerequisites

- A [Xero](https://www.xero.com/) account with at least one organisation
- Access to the [Xero developer portal](https://developer.xero.com/app/manage)

## Step 1: Create a Xero app

1. Sign in to the [Xero developer portal](https://developer.xero.com/app/manage) and select **New app**.
2. Enter an app name and choose the **Web app** integration type.
3. Enter your company URL and add a redirect URI, for example `http://localhost:8080/callback`.
4. Accept the terms and select **Create app**.

## Step 2: Get the client credentials

1. Open the **Configuration** page of the app.
2. Generate a client secret.
3. Note down the client ID and the client secret.

## Step 3: Get a refresh token

1. Direct the user to the authorization URL, replacing `YOUR_CLIENT_ID` and `YOUR_REDIRECT_URI`, and replace `YOUR_STATE` with a random, unguessable value generated for this request (for example, with `openssl rand -hex 16`). Include the `offline_access` scope so that a refresh token is issued.

   ```
   https://login.xero.com/identity/connect/authorize?response_type=code&client_id=YOUR_CLIENT_ID&redirect_uri=YOUR_REDIRECT_URI&scope=openid profile email assets offline_access&state=YOUR_STATE
   ```

2. Check that the `state` returned to your redirect URI matches the value you sent, and stop if it does not.
3. Exchange the authorization code for tokens. curl prompts for the client secret, so it is not echoed or kept in your shell history.

   ```bash
   curl -X POST https://identity.xero.com/connect/token \
     -u CLIENT_ID \
     -d "grant_type=authorization_code&code=AUTHORIZATION_CODE&redirect_uri=YOUR_REDIRECT_URI"
   ```

   The response contains an `access_token` and a `refresh_token`. Use the `assets.read` scope instead of `assets` if the app only needs read access.

## Step 4: Find the tenant ID

1. Every request must carry the ID of the Xero organisation it acts on. List the organisations the user connected to your app:

   ```bash
   curl -X GET https://api.xero.com/connections \
     -H "Authorization: Bearer YOUR_ACCESS_TOKEN"
   ```

2. Use the `tenantId` of the organisation you want to work with. Each request sends it in the `xero-tenant-id` header.

## Next steps

- [Action Reference](action-reference.md) - Available operations
