---
connector: true
connector_name: "ebay.browse"
title: "Setup Guide"
description: "How to set up and configure the ballerinax/ebay.browse connector."
---

# Setup Guide

To use the eBay Browse connector, you need an eBay developer account and an application keyset. If you do not have an eBay developer account, you can sign up through the [eBay Developer Program signup](https://developer.ebay.com/signin).

## Prerequisites

- An eBay developer account with an application keyset for the Production environment

## Step 1: Create an application keyset

1. Sign in to the [eBay Developer Program](https://developer.ebay.com/) and open **Application Keys** from your account menu.

2. Create a keyset for the **Production** environment. The connector targets the Production endpoints (`https://api.ebay.com/buy/browse/v1` and its token URL) by default, so the quickstart below uses Production credentials only.

3. Note down the **App ID (Client ID)** and the **Cert ID (Client Secret)** of the keyset.

## Step 2: Understand the authorization

The Browse API uses the OAuth 2.0 client credentials grant. The connector exchanges the client ID and client secret for an application access token and refreshes it automatically. The token is requested with the `https://api.ebay.com/oauth/api_scope` scope, which grants access to public eBay data.

## Next steps

- [Action Reference](action-reference.md): Available operations
- [Example](example.md): Build an integration with the connector
