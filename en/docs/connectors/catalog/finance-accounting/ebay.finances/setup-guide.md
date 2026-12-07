---
connector: true
connector_name: "ebay.finances"
title: "Setup Guide"
description: "How to set up and configure the ballerinax/ebay.finances connector."
---

To use the connector, you need an eBay developer account and a user access token that grants the `sell.finances` scope.

## Prerequisites

- An [eBay Developers Program](https://developer.ebay.com/) account
- An eBay seller account for which you want to retrieve financial data

## Step 1: Create an eBay developer account

1. Sign up for the [eBay Developers Program](https://developer.ebay.com/) and sign in.

## Step 2: Register an application and obtain API keys

1. Open the [Application Keys](https://developer.ebay.com/my/keys) page.
2. Create a keyset for the Production environment.
3. Note the **App ID (Client ID)** and the **Cert ID (Client Secret)**.

## Step 3: Add an OAuth redirect URL

1. Under **User Tokens** for the keyset, add an OAuth redirect URL (RuName) for your application.

## Step 4: Obtain a user access token

1. Direct the seller to eBay's consent page using the RuName and the scope `https://api.ebay.com/oauth/api_scope/sell.finances`, adding `https://api.ebay.com/oauth/api_scope/sell.finances.earnings.read` for order earnings.
2. Exchange the authorization code returned to your redirect URL for a user token at `https://api.ebay.com/identity/v1/oauth2/token`.
3. Keep the **refresh token** from the response.

:::note
Finances API calls made on behalf of EU and UK sellers also require a digital signature. See eBay's [Digital Signatures for APIs](https://developer.ebay.com/develop/guides/digital-signatures-for-apis) guide.
:::

## Next steps

- [Action Reference](action-reference.md) - Available operations
