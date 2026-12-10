---
connector: true
connector_name: "avaza"
title: "Setup Guide"
description: "How to set up and configure the ballerinax/avaza connector."
---

# Setup Guide

To use the Avaza connector, you need an Avaza account and either a personal access token or an OAuth 2.0 application credential.

## Prerequisites

- An active [Avaza](https://www.avaza.com/) account
- Administrator permissions in your Avaza account (required to access API settings)

## Step 1: Sign in to your Avaza account

Log in to your Avaza account at [avaza.com](https://www.avaza.com/). API credential management requires Administrator-level access.

## Step 2: Open API settings and create credentials

Navigate to your account's API settings. You can either:

- **Personal access token**: Create a personal access token directly in the API settings page. Copy and store the token securely; it will not be shown again.

- **OAuth 2.0 application**: Register a new OAuth 2.0 application to obtain a **client ID** and **client secret**.

:::note
A personal access token is the simplest option for single-account integrations. Use an OAuth 2.0 application when building integrations on behalf of multiple Avaza accounts or when your use case requires a refresh token flow.
:::

## Step 3: Obtain OAuth 2.0 tokens (OAuth 2.0 applications only)

If you registered an OAuth 2.0 application, complete the authorization flow:

1. Direct your users to the Avaza authorization endpoint:

   ```
   https://any.avaza.com/oauth2/authorize
   ```

   Include the OAuth 2.0 scopes your integration requires (for example, `read_projects` and `write_projects`).

2. After the user authorizes the application, exchange the returned authorization code for tokens at:

   ```
   https://any.avaza.com/oauth2/token
   ```

   The response contains an **access token** and a **refresh token**.

3. Store the client ID, client secret, and refresh token securely. The connector uses them to obtain fresh access tokens automatically via the refresh token grant.

## Next steps

- [Action Reference](action-reference.md) - Available operations