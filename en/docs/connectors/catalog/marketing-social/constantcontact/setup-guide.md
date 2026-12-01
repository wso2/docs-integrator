---
connector: true
connector_name: "constantcontact"
title: "Setup Guide"
description: "How to set up and configure the ballerinax/constantcontact connector."
---

# Setup Guide

To use the Constant Contact connector, you need an OAuth 2.0 access token for your Constant Contact account.

## Prerequisites

- A Constant Contact account with access to the developer portal

## Step 1: Create an application

1. Sign in to the [Constant Contact developer portal](https://developer.constantcontact.com/) with your Constant Contact account.
2. Open **My Applications** and create a new application.
3. Copy the application's **API Key** (client ID) and create a **client secret**.

## Step 2: Configure the redirect URI and scopes

1. Add a redirect URI for your application.
2. Select the scopes the application needs, such as `contact_data`, `campaign_data` and `account_read`.
3. If you configure the connector with a refresh token, also select the optional `offline_access` scope, which is required for a refresh token to be issued.

## Step 3: Authorize the application and get the tokens

1. Authorize the application using the OAuth 2.0 authorization code flow against `https://authz.constantcontact.com/oauth2/default/v1/authorize`.
2. Exchange the returned code at `https://authz.constantcontact.com/oauth2/default/v1/token`.
3. Keep the returned access token, or the refresh token together with the client ID and client secret, to configure the connector.

## Next steps

- [Action Reference](action-reference.md): Available operations
- [Example](example.md): Build an integration with the connector
