---
connector: true
connector_name: "ebay.analytics"
title: "Setup Guide"
description: "How to set up and configure the ballerinax/ebay.analytics connector."
---

# Setup Guide

To use the eBay Analytics connector you need an eBay developer account with an OAuth credential scoped to the analytics API.

## Prerequisites

- An eBay seller account
- Access to the [eBay Developers Program](https://developer.ebay.com/)

## Step 1: Register for the eBay Developers Program

1. Sign up for the [eBay Developers Program](https://developer.ebay.com/) and sign in.
2. Create a new application keyset from the developer dashboard.

:::note
Each keyset is associated with either the Sandbox or Production environment. Use the Production keyset to access live seller data.
:::

## Step 2: Obtain application credentials

1. Open the keyset detail page.
2. Note the **App ID (Client ID)**, which identifies your application.
3. Note the **Cert ID (Client Secret)**, the shared secret used to authenticate token requests.

Keep these values private; treat them as passwords.

## Step 3: Grant the analytics scope and obtain a refresh token

1. Use eBay's Authorization Code Grant flow to have a seller authorize your application for the `https://api.ebay.com/oauth/api_scope/sell.analytics.readonly` scope.
2. Exchange the authorization code returned at the end of the flow for an access token and a **refresh token**.
3. Keep the refresh token: the connector uses it to obtain new access tokens automatically.

:::note
The token refresh endpoint is `https://api.ebay.com/identity/v1/oauth2/token`. This value is pre-configured in the connector's `OAuth2RefreshTokenGrantConfig` as the `refreshUrl`.
:::

## Next steps

- [Action Reference](action-reference.md) - Available operations