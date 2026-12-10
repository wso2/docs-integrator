---
connector: true
connector_name: "ebay.negotiation"
title: "Setup Guide"
description: "How to set up and configure the ballerinax/ebay.negotiation connector."
---

# Setup Guide

To use the eBay Negotiation connector, you need an eBay developer account and an OAuth 2.0 user token that is authorized for the seller inventory scope.

## Prerequisites

- An [eBay](https://www.ebay.com) seller account
- An [eBay Developers Program](https://developer.ebay.com/) account

## Step 1: Create an application keyset

Sign up at the [eBay Developers Program](https://developer.ebay.com/) and navigate to the **Application Keys** page to create a new application. Once created, note the **App ID (Client ID)** and **Cert ID (Client Secret)** from your production keyset — you will need these to authenticate the connector.

## Step 2: Configure OAuth and grant the required scope

In your application's settings, configure the OAuth redirect URI (RuName) under **User Tokens**. Grant the `https://api.ebay.com/oauth/api_scope/sell.inventory` scope to allow the application to access seller inventory data on behalf of the authenticated user.

:::note
The `sell.inventory` scope is required for all Negotiation API operations. Without it, calls to find eligible listings or send offers will be rejected.
:::

## Step 3: Obtain a refresh token

Complete the OAuth consent flow as the seller. After the seller grants consent, exchange the returned authorization code at `https://api.ebay.com/identity/v1/oauth2/token` to obtain a long-lived refresh token. Keep the **client ID**, **client secret**, and **refresh token** available — these are the credentials the connector uses to authenticate.

## Next steps

- [Action Reference](action-reference.md) - Available operations