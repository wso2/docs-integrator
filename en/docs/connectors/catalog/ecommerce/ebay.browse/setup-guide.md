---
connector: true
connector_name: "ebay.browse"
title: "Setup Guide"
description: "How to set up and configure the ballerinax/ebay.browse connector."
---

# Setup Guide

To use the eBay Browse connector, you need an eBay developer account and an application keyset with OAuth 2.0 client credentials.

## Prerequisites

- An [eBay Developer Program](https://developer.ebay.com/) account

## Create an application keyset

1. Sign in to the [eBay Developer Program](https://developer.ebay.com/) and open **Application Keys** from your account menu.

2. Create a keyset for the **Production** environment. The connector targets the Production endpoints (`https://api.ebay.com/buy/browse/v1`) by default.

3. Note down the **App ID (Client ID)** and the **Cert ID (Client Secret)** of the keyset. These are the credentials you will pass to the connector.

## Understand the authorization flow

The Browse API uses the OAuth 2.0 client credentials grant. The connector exchanges the client ID and client secret for an application access token and refreshes it automatically. The token is requested with the `https://api.ebay.com/oauth/api_scope` scope, which grants read access to public eBay data.

:::note
The client credentials grant gives access to public eBay data only. If your application needs to act on behalf of a buyer (for example, to place orders), you must use the authorization code grant, which is outside the scope of the Browse connector.
:::

## Next steps

- [Action Reference](action-reference.md) - Available operations